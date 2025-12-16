import React, { useState, useEffect, useMemo } from 'react';
import { 
  Search, 
  Database, 
  MapPin, 
  Download, 
  Filter, 
  CheckCircle, 
  AlertCircle, 
  Loader, 
  Users, 
  Building2, 
  FileText,
  BrainCircuit,
  TrendingUp,
  Globe,
  Briefcase,
  ChevronRight
} from 'lucide-react';

/**
 * MOCK DATA GENERATION
 * Simulating the "Identification" and "Enrichment" stages.
 */
const MOCK_LEADS = [
  {
    id: 1,
    name: "Dr. Elena Rostova",
    title: "Director of Toxicology",
    company: "HepaLife Therapeutics",
    location_person: "Cambridge, MA",
    location_hq: "Cambridge, MA",
    email: "e.rostova@hepalife.bio",
    linkedin: "linkedin.com/in/erostova",
    funding_series: "Series B", // +20
    technographic: "Uses Organ-on-Chip", // +15
    recent_paper: true, // +40 (DILI paper)
    paper_topic: "Drug-Induced Liver Injury in 3D Models",
    role_keywords: ["Toxicology", "Safety"], // +30
    is_remote: false
  },
  {
    id: 2,
    name: "James Chen",
    title: "Head of Preclinical Safety",
    company: "Vertex Pharmaceuticals",
    location_person: "Boulder, CO", // Remote
    location_hq: "Boston, MA",
    email: "james.chen@vrtx.com",
    linkedin: "linkedin.com/in/jchen-safety",
    funding_series: "Public", // 0
    technographic: "Standard Assays", // 0
    recent_paper: false, // 0
    role_keywords: ["Safety", "Preclinical"], // +30
    is_remote: true
  },
  {
    id: 3,
    name: "Sarah Miller",
    title: "Senior Scientist, Hepatic Biology",
    company: "Novo Nordisk",
    location_person: "Oxford, UK",
    location_hq: "Bagsværd, Denmark",
    email: "s.miller@novonordisk.com",
    linkedin: "linkedin.com/in/smiller-bio",
    funding_series: "Public",
    technographic: "Exploring NAMs", // +10
    recent_paper: true, // +40
    paper_topic: "Long-term hepatocyte functionality",
    role_keywords: ["Hepatic", "Scientist"], // +30
    is_remote: false
  },
  {
    id: 4,
    name: "Michael Ross",
    title: "VP of Drug Safety",
    company: "Xenon Future",
    location_person: "San Francisco, CA",
    location_hq: "San Francisco, CA",
    email: "m.ross@xenonfuture.com",
    linkedin: "linkedin.com/in/mross-safety",
    funding_series: "Series A", // +20
    technographic: "None",
    recent_paper: false,
    role_keywords: ["Safety", "VP"], // +30
    is_remote: false
  },
  {
    id: 5,
    name: "Dr. Aris Thorne",
    title: "Research Fellow",
    company: "University of Basel",
    location_person: "Basel, Switzerland",
    location_hq: "Basel, Switzerland",
    email: "aris.thorne@unibas.ch",
    linkedin: "linkedin.com/in/athorne",
    funding_series: "Grant Funded", // +10 (approx)
    technographic: "3D Models", // +15
    recent_paper: true, // +40
    paper_topic: "Microphysiological Systems for Tox",
    role_keywords: ["Research"], // Low match
    is_remote: false
  },
  {
    id: 6,
    name: "Jessica Wu",
    title: "Toxicology Associate",
    company: "Amgen",
    location_person: "Thousand Oaks, CA",
    location_hq: "Thousand Oaks, CA",
    email: "jwu@amgen.com",
    linkedin: "linkedin.com/in/jesswu",
    funding_series: "Public",
    technographic: "Standard Assays",
    recent_paper: false,
    role_keywords: ["Toxicology"], // +30
    is_remote: false
  }
];

/**
 * SCORING ENGINE
 * Implements the "Propensity to Buy" logic described in the prompt.
 */
const calculateScore = (lead) => {
  let score = 0;
  let breakdown = [];

  // 1. Role Fit (+30)
  const highValueKeywords = ["Toxicology", "Safety", "Hepatic", "3D", "Preclinical", "Head", "Director", "VP"];
  const matches = highValueKeywords.filter(kw => lead.title.includes(kw) || lead.role_keywords.some(rk => rk.includes(kw)));
  if (matches.length > 0) {
    score += 30;
    breakdown.push({ label: "Role Fit (Title)", points: 30 });
  } else {
    // Partial credit for lower titles
    score += 10;
    breakdown.push({ label: "Role Fit (General)", points: 10 });
  }

  // 2. Company Intent (+20)
  if (["Series A", "Series B"].includes(lead.funding_series)) {
    score += 20;
    breakdown.push({ label: "Funding (Series A/B)", points: 20 });
  }

  // 3. Technographic (+10 to +15)
  if (lead.technographic.includes("3D") || lead.technographic.includes("Organ-on-Chip")) {
    score += 15;
    breakdown.push({ label: "Uses Similar Tech", points: 15 });
  } else if (lead.technographic.includes("NAMs")) {
    score += 10;
    breakdown.push({ label: "Open to NAMs", points: 10 });
  }

  // 4. Location (+10)
  const hubs = ["Boston", "Cambridge", "San Francisco", "Bay Area", "Basel", "Oxford", "London"];
  const inHub = hubs.some(hub => lead.location_person.includes(hub) || lead.location_hq.includes(hub));
  if (inHub) {
    score += 10;
    breakdown.push({ label: "Located in BioHub", points: 10 });
  }

  // 5. Scientific Intent (+40)
  if (lead.recent_paper) {
    score += 40;
    breakdown.push({ label: "Published Recent Paper", points: 40 });
  }

  // Cap at 100
  return { total: Math.min(score, 100), breakdown };
};

// Process initial data
const PROCESSED_DATA = MOCK_LEADS.map(lead => ({
  ...lead,
  scoreData: calculateScore(lead)
})).sort((a, b) => b.scoreData.total - a.scoreData.total);


export default function LeadGenDashboard() {
  const [activeTab, setActiveTab] = useState('dashboard'); // 'agent' or 'dashboard'
  const [isCrawling, setIsCrawling] = useState(false);
  const [crawlProgress, setCrawlProgress] = useState(0);
  const [crawlStatus, setCrawlStatus] = useState("");
  const [leads, setLeads] = useState(PROCESSED_DATA);
  const [searchTerm, setSearchTerm] = useState("");
  const [filterScore, setFilterScore] = useState(0);

  // Simulation of the Agent/Crawler
  const startCrawl = () => {
    setIsCrawling(true);
    setCrawlProgress(0);
    setActiveTab('agent');
    
    const steps = [
      { p: 10, msg: "Initializing Agent... Connecting to LinkedIn API..." },
      { p: 25, msg: "Scanning target profiles: 'Director of Toxicology'..." },
      { p: 40, msg: "Enrichment: Querying PubMed for recent authors..." },
      { p: 55, msg: "Enrichment: Cross-referencing SOT Conference attendees..." },
      { p: 70, msg: "Enrichment: Fetching funding data from Crunchbase..." },
      { p: 85, msg: "Ranking: Applying 'Propensity to Buy' algorithm..." },
      { p: 100, msg: "Complete! 500+ Profiles processed." }
    ];

    let currentStep = 0;

    const interval = setInterval(() => {
      if (currentStep >= steps.length) {
        clearInterval(interval);
        setIsCrawling(false);
        setActiveTab('dashboard');
        return;
      }
      setCrawlProgress(steps[currentStep].p);
      setCrawlStatus(steps[currentStep].msg);
      currentStep++;
    }, 800);
  };

  const filteredLeads = useMemo(() => {
    return leads.filter(lead => {
      const matchesSearch = 
        lead.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
        lead.company.toLowerCase().includes(searchTerm.toLowerCase()) ||
        lead.location_person.toLowerCase().includes(searchTerm.toLowerCase()) ||
        lead.title.toLowerCase().includes(searchTerm.toLowerCase());
      
      const matchesScore = lead.scoreData.total >= filterScore;

      return matchesSearch && matchesScore;
    });
  }, [leads, searchTerm, filterScore]);

  const handleExport = () => {
    const headers = "Rank,Score,Name,Title,Company,Location,HQ,Remote?,Email,Recent Paper\n";
    const rows = filteredLeads.map((l, i) => 
      `${i+1},${l.scoreData.total},${l.name},"${l.title}",${l.company},"${l.location_person}","${l.location_hq}",${l.is_remote ? 'Yes' : 'No'},${l.email},${l.recent_paper ? 'Yes' : 'No'}`
    ).join("\n");
    
    const blob = new Blob([headers + rows], { type: 'text/csv' });
    const url = window.URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'euprime_leads_export.csv';
    a.click();
  };

  return (
    <div className="min-h-screen bg-slate-50 font-sans text-slate-900">
      {/* HEADER */}
      <header className="bg-white border-b border-slate-200 sticky top-0 z-10 shadow-sm">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="bg-indigo-600 p-2 rounded-lg">
              <BrainCircuit className="h-6 w-6 text-white" />
            </div>
            <div>
              <h1 className="text-xl font-bold text-slate-900 tracking-tight">Euprime <span className="text-indigo-600">LeadAgent</span></h1>
              <p className="text-xs text-slate-500 font-medium">Automated BD Intelligence</p>
            </div>
          </div>
          
          <div className="flex items-center gap-4">
            <button 
              onClick={() => setActiveTab('dashboard')}
              className={`text-sm font-medium px-3 py-2 rounded-md transition-colors ${activeTab === 'dashboard' ? 'text-indigo-600 bg-indigo-50' : 'text-slate-600 hover:text-slate-900'}`}
            >
              Results Dashboard
            </button>
            <button 
              onClick={() => setActiveTab('agent')}
              className={`text-sm font-medium px-3 py-2 rounded-md transition-colors ${activeTab === 'agent' ? 'text-indigo-600 bg-indigo-50' : 'text-slate-600 hover:text-slate-900'}`}
            >
              Agent Configuration
            </button>
            <button 
              onClick={startCrawl}
              disabled={isCrawling}
              className={`flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-semibold text-white shadow-sm transition-all
                ${isCrawling ? 'bg-slate-400 cursor-not-allowed' : 'bg-indigo-600 hover:bg-indigo-700 hover:shadow-md active:transform active:scale-95'}
              `}
            >
              {isCrawling ? <Loader className="h-4 w-4 animate-spin" /> : <Search className="h-4 w-4" />}
              {isCrawling ? "Agent Working..." : "Launch Web Agent"}
            </button>
          </div>
        </div>
      </header>

      {/* MAIN CONTENT */}
      <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        
        {/* AGENT VIEW (CRAWLER SIMULATION) */}
        {activeTab === 'agent' && (
          <div className="animate-in fade-in slide-in-from-bottom-4 duration-500">
            <div className="bg-white rounded-xl shadow-sm border border-slate-200 p-8 max-w-3xl mx-auto">
              <div className="text-center mb-8">
                <h2 className="text-2xl font-bold text-slate-800">Agent Status Console</h2>
                <p className="text-slate-500 mt-2">Real-time monitoring of data harvesting and enrichment processes.</p>
              </div>

              {/* Progress Visualization */}
              <div className="space-y-6">
                <div className="bg-slate-100 rounded-full h-4 overflow-hidden shadow-inner">
                  <div 
                    className="bg-indigo-600 h-full rounded-full transition-all duration-700 ease-out relative overflow-hidden"
                    style={{ width: `${crawlProgress}%` }}
                  >
                     <div className="absolute inset-0 bg-white/20 animate-[shimmer_2s_infinite]"></div>
                  </div>
                </div>
                
                <div className="flex items-center justify-between text-sm font-medium">
                  <span className="text-slate-500">Progress</span>
                  <span className="text-indigo-700">{crawlProgress}%</span>
                </div>

                <div className="bg-slate-50 border border-slate-200 rounded-lg p-6 space-y-4">
                  <div className="flex items-start gap-3">
                    <div className={`mt-0.5 p-1 rounded-full ${crawlProgress > 10 ? 'bg-green-100 text-green-600' : 'bg-slate-200 text-slate-400'}`}>
                      <Users className="h-4 w-4" />
                    </div>
                    <div>
                      <h4 className="font-semibold text-slate-800">Stage 1: Identification</h4>
                      <p className="text-sm text-slate-500">Scanning LinkedIn Sales Navigator & Xing for "Toxicology", "Safety Assessment".</p>
                    </div>
                  </div>

                  <div className="flex items-start gap-3">
                    <div className={`mt-0.5 p-1 rounded-full ${crawlProgress > 40 ? 'bg-green-100 text-green-600' : 'bg-slate-200 text-slate-400'}`}>
                      <Database className="h-4 w-4" />
                    </div>
                    <div>
                      <h4 className="font-semibold text-slate-800">Stage 2: Enrichment</h4>
                      <p className="text-sm text-slate-500">Querying PubMed (DILI, Hepatic models) & SOT Attendees. Fetching Emails.</p>
                    </div>
                  </div>

                  <div className="flex items-start gap-3">
                    <div className={`mt-0.5 p-1 rounded-full ${crawlProgress > 80 ? 'bg-green-100 text-green-600' : 'bg-slate-200 text-slate-400'}`}>
                      <TrendingUp className="h-4 w-4" />
                    </div>
                    <div>
                      <h4 className="font-semibold text-slate-800">Stage 3: Probability Ranking</h4>
                      <p className="text-sm text-slate-500">Calculating scores based on Funding, Location, and Scientific Intent.</p>
                    </div>
                  </div>
                </div>

                <div className="text-center text-sm font-mono text-slate-500 pt-4 border-t border-slate-100">
                  {crawlStatus || "Agent ready. Click 'Launch Web Agent' to begin."}
                </div>
              </div>
            </div>
          </div>
        )}

        {/* DASHBOARD VIEW */}
        {activeTab === 'dashboard' && (
          <div className="space-y-6 animate-in fade-in duration-500">
            
            {/* KPI CARDS */}
            <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
              <div className="bg-white p-5 rounded-xl border border-slate-200 shadow-sm">
                <p className="text-sm font-medium text-slate-500 mb-1">Total Leads Scanned</p>
                <div className="text-3xl font-bold text-slate-900">1,248</div>
              </div>
              <div className="bg-white p-5 rounded-xl border border-indigo-100 shadow-sm ring-1 ring-indigo-50">
                <p className="text-sm font-medium text-indigo-600 mb-1">High Propensity (&gt;80)</p>
                <div className="text-3xl font-bold text-indigo-700">142</div>
              </div>
              <div className="bg-white p-5 rounded-xl border border-slate-200 shadow-sm">
                <p className="text-sm font-medium text-slate-500 mb-1">Recent Funding Detected</p>
                <div className="text-3xl font-bold text-slate-900">56</div>
              </div>
              <div className="bg-white p-5 rounded-xl border border-slate-200 shadow-sm">
                <p className="text-sm font-medium text-slate-500 mb-1">DILI Paper Authors</p>
                <div className="text-3xl font-bold text-slate-900">28</div>
              </div>
            </div>

            {/* CONTROLS */}
            <div className="flex flex-col md:flex-row justify-between items-center gap-4 bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
              <div className="flex items-center gap-4 w-full md:w-auto">
                <div className="relative w-full md:w-80">
                  <Search className="absolute left-3 top-1/2 -translate-y-1/2 h-4 w-4 text-slate-400" />
                  <input 
                    type="text" 
                    placeholder="Search by keyword, location, or company..."
                    className="w-full pl-10 pr-4 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none"
                    value={searchTerm}
                    onChange={(e) => setSearchTerm(e.target.value)}
                  />
                </div>
                
                <div className="flex items-center gap-2 border-l border-slate-200 pl-4">
                  <Filter className="h-4 w-4 text-slate-400" />
                  <select 
                    className="text-sm border-none bg-transparent focus:ring-0 text-slate-600 font-medium cursor-pointer"
                    value={filterScore}
                    onChange={(e) => setFilterScore(Number(e.target.value))}
                  >
                    <option value="0">All Scores</option>
                    <option value="50">Score &gt; 50</option>
                    <option value="80">Score &gt; 80 (High Priority)</option>
                  </select>
                </div>
              </div>

              <button 
                onClick={handleExport}
                className="flex items-center gap-2 px-4 py-2 text-sm font-medium text-slate-600 hover:text-indigo-600 hover:bg-indigo-50 rounded-lg transition-colors border border-transparent hover:border-indigo-100"
              >
                <Download className="h-4 w-4" />
                Export to CSV
              </button>
            </div>

            {/* MAIN TABLE */}
            <div className="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
              <div className="overflow-x-auto">
                <table className="w-full text-left">
                  <thead>
                    <tr className="bg-slate-50 border-b border-slate-200 text-xs uppercase tracking-wider text-slate-500 font-semibold">
                      <th className="px-6 py-4">Rank / Score</th>
                      <th className="px-6 py-4">Prospect Details</th>
                      <th className="px-6 py-4">Role & Company</th>
                      <th className="px-6 py-4">Location (Remote Check)</th>
                      <th className="px-6 py-4">Signals Detected</th>
                      <th className="px-6 py-4 text-right">Action</th>
                    </tr>
                  </thead>
                  <tbody className="divide-y divide-slate-100">
                    {filteredLeads.map((lead, index) => (
                      <tr key={lead.id} className="hover:bg-slate-50 transition-colors group">
                        {/* SCORE COLUMN */}
                        <td className="px-6 py-4 whitespace-nowrap">
                          <div className="flex items-center gap-3">
                            <span className="text-slate-400 font-mono w-6 text-sm">#{index + 1}</span>
                            <div className="relative group/tooltip">
                              <div className="relative h-10 w-10 flex items-center justify-center">
                                <svg className="h-full w-full transform -rotate-90">
                                  <circle cx="20" cy="20" r="18" stroke="#e2e8f0" strokeWidth="4" fill="none" />
                                  <circle 
                                    cx="20" cy="20" r="18" 
                                    stroke={lead.scoreData.total > 80 ? "#4f46e5" : lead.scoreData.total > 50 ? "#f59e0b" : "#94a3b8"} 
                                    strokeWidth="4" 
                                    fill="none" 
                                    strokeDasharray="113" 
                                    strokeDashoffset={113 - (113 * lead.scoreData.total) / 100}
                                  />
                                </svg>
                                <span className={`absolute text-xs font-bold ${lead.scoreData.total > 80 ? "text-indigo-700" : "text-slate-600"}`}>
                                  {lead.scoreData.total}
                                </span>
                              </div>
                              {/* HOVER TOOLTIP FOR SCORE BREAKDOWN */}
                              <div className="absolute left-14 top-0 z-50 hidden group-hover/tooltip:block w-64 p-3 bg-slate-900 text-white text-xs rounded-lg shadow-xl">
                                <p className="font-bold mb-2 border-b border-slate-700 pb-1">Score Breakdown</p>
                                <ul className="space-y-1">
                                  {lead.scoreData.breakdown.map((item, i) => (
                                    <li key={i} className="flex justify-between">
                                      <span>{item.label}</span>
                                      <span className="text-green-400">+{item.points}</span>
                                    </li>
                                  ))}
                                </ul>
                              </div>
                            </div>
                          </div>
                        </td>

                        {/* NAME & CONTACT */}
                        <td className="px-6 py-4">
                          <div className="flex items-start gap-3">
                            <div className="h-10 w-10 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 font-bold border border-slate-200">
                              {lead.name.charAt(0)}
                            </div>
                            <div>
                              <div className="font-semibold text-slate-900">{lead.name}</div>
                              <div className="flex items-center gap-2 mt-1">
                                <a href="#" className="text-xs text-indigo-600 hover:underline flex items-center gap-1">
                                  <div className="bg-indigo-100 p-0.5 rounded">
                                    <Briefcase className="h-3 w-3" />
                                  </div>
                                  LinkedIn
                                </a>
                                <span className="text-slate-300">|</span>
                                <span className="text-xs text-slate-500">{lead.email}</span>
                              </div>
                            </div>
                          </div>
                        </td>

                        {/* ROLE & COMPANY */}
                        <td className="px-6 py-4">
                          <div className="space-y-1">
                            <div className="text-sm font-medium text-slate-900">{lead.title}</div>
                            <div className="flex items-center gap-1.5 text-xs text-slate-500">
                              <Building2 className="h-3 w-3" />
                              {lead.company}
                              {["Series A", "Series B"].includes(lead.funding_series) && (
                                <span className="bg-green-100 text-green-700 px-1.5 py-0.5 rounded border border-green-200 font-medium text-[10px]">
                                  {lead.funding_series}
                                </span>
                              )}
                            </div>
                          </div>
                        </td>

                        {/* LOCATION */}
                        <td className="px-6 py-4">
                          <div className="space-y-1">
                            <div className="flex items-center gap-1.5 text-sm text-slate-700">
                              <MapPin className="h-3.5 w-3.5 text-slate-400" />
                              {lead.location_person}
                              {lead.is_remote && (
                                <span className="bg-amber-100 text-amber-700 px-1.5 py-0.5 rounded text-[10px] font-medium border border-amber-200">
                                  REMOTE
                                </span>
                              )}
                            </div>
                            {lead.is_remote && (
                              <div className="text-xs text-slate-400 pl-5">
                                HQ: {lead.location_hq}
                              </div>
                            )}
                          </div>
                        </td>

                        {/* SIGNALS */}
                        <td className="px-6 py-4">
                          <div className="flex flex-wrap gap-2">
                            {lead.recent_paper && (
                              <div className="flex items-center gap-1 px-2 py-1 bg-purple-50 text-purple-700 rounded-md border border-purple-100 text-xs">
                                <FileText className="h-3 w-3" />
                                <span className="max-w-[120px] truncate" title={lead.paper_topic}>Published Paper</span>
                              </div>
                            )}
                            {lead.technographic.includes("3D") && (
                              <div className="flex items-center gap-1 px-2 py-1 bg-blue-50 text-blue-700 rounded-md border border-blue-100 text-xs">
                                <BrainCircuit className="h-3 w-3" />
                                3D Models
                              </div>
                            )}
                          </div>
                        </td>

                        {/* ACTION */}
                        <td className="px-6 py-4 text-right">
                          <button className="text-slate-400 hover:text-indigo-600 transition-colors">
                            <ChevronRight className="h-5 w-5" />
                          </button>
                        </td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
              
              <div className="bg-slate-50 px-6 py-4 border-t border-slate-200 flex items-center justify-between text-xs text-slate-500">
                <span>Showing {filteredLeads.length} qualified leads</span>
                <div className="flex gap-2">
                  <span className="flex items-center gap-1"><span className="w-2 h-2 rounded-full bg-indigo-600"></span> High Priority</span>
                  <span className="flex items-center gap-1"><span className="w-2 h-2 rounded-full bg-amber-500"></span> Medium</span>
                  <span className="flex items-center gap-1"><span className="w-2 h-2 rounded-full bg-slate-400"></span> Low</span>
                </div>
              </div>
            </div>

          </div>
        )}
      </main>
    </div>
  );
}
