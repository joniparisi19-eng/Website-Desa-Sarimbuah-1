# Website-Desa-Sarimbuah-1
Projek web pertama saya
import React, { useState, useEffect, useRef } from 'react';
import { 
  Home, 
  Users, 
  Info, 
  FileText, 
  MessageSquare, 
  ShieldCheck, 
  TrendingUp, 
  MapPin, 
  Phone,
  Mail,
  Send,
  Loader2,
  Menu,
  X,
  Bot
} from 'lucide-react';

const apiKey = ""; // API Key otomatis terisi oleh environment

const App = () => {
  const [activeTab, setActiveTab] = useState('home');
  const [isMenuOpen, setIsMenuOpen] = useState(false);
  const [chatInput, setChatInput] = useState("");
  const [chatHistory, setChatHistory] = useState([
    { role: 'assistant', text: "Halo! Saya Asisten AI Desa. Ada yang bisa saya bantu terkait layanan desa atau informasi publik?" }
  ]);
  const [isTyping, setIsTyping] = useState(false);
  const chatEndRef = useRef(null);

  // Auto scroll chat
  useEffect(() => {
    chatEndRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [chatHistory]);

  const handleSendMessage = async (e) => {
    e.preventDefault();
    if (!chatInput.trim()) return;

    const userMessage = chatInput;
    setChatHistory(prev => [...prev, { role: 'user', text: userMessage }]);
    setChatInput("");
    setIsTyping(true);

    try {
      const systemPrompt = `Anda adalah asisten AI resmi untuk platform Digitalisasi Desa. 
      Tugas Anda adalah membantu warga memberikan informasi tentang:
      1. Syarat pembuatan KTP, KK, dan surat pengantar.
      2. Informasi potensi desa (pertanian, wisata).
      3. Penjelasan transparansi dana desa.
      Gunakan bahasa Indonesia yang sopan, ramah, dan profesional. Jika tidak tahu, sarankan untuk datang ke kantor Balai Desa.`;

      const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{ parts: [{ text: `User query: ${userMessage}` }] }],
          systemInstruction: { parts: [{ text: systemPrompt }] }
        })
      });

      const result = await response.json();
      const aiResponse = result.candidates?.[0]?.content?.parts?.[0]?.text || "Maaf, terjadi kendala teknis. Silakan coba lagi nanti.";
      
      setChatHistory(prev => [...prev, { role: 'assistant', text: aiResponse }]);
    } catch (error) {
      setChatHistory(prev => [...prev, { role: 'assistant', text: "Gagal terhubung ke server AI. Pastikan koneksi internet stabil." }]);
    } finally {
      setIsTyping(false);
    }
  };

  const NavItem = ({ id, icon: Icon, label }) => (
    <button
      onClick={() => { setActiveTab(id); setIsMenuOpen(false); }}
      className={`flex items-center space-x-2 px-4 py-2 rounded-lg transition-all ${
        activeTab === id ? 'bg-emerald-600 text-white shadow-md' : 'text-gray-600 hover:bg-emerald-50'
      }`}
    >
      <Icon size={18} />
      <span className="font-medium">{label}</span>
    </button>
  );

  return (
    <div className="min-h-screen bg-slate-50 flex flex-col font-sans text-slate-900">
      {/* Header */}
      <header className="bg-white border-b sticky top-0 z-50">
        <div className="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
          <div className="flex items-center space-x-2">
            <div className="bg-emerald-600 p-2 rounded-lg text-white">
              <ShieldCheck size={24} />
            </div>
            <div>
              <h1 className="font-bold text-xl leading-tight text-emerald-900">Desa Mandiri</h1>
              <p className="text-xs text-emerald-600 font-semibold tracking-wider">PORTAL DIGITALISASI</p>
            </div>
          </div>

          {/* Desktop Nav */}
          <nav className="hidden md:flex space-x-2">
            <NavItem id="home" icon={Home} label="Beranda" />
            <NavItem id="profil" icon={Info} label="Profil" />
            <NavItem id="layanan" icon={FileText} label="Layanan" />
            <NavItem id="ai" icon={Bot} label="Asisten AI" />
          </nav>

          {/* Mobile Menu Toggle */}
          <button className="md:hidden p-2" onClick={() => setIsMenuOpen(!isMenuOpen)}>
            {isMenuOpen ? <X /> : <Menu />}
          </button>
        </div>

        {/* Mobile Nav */}
        {isMenuOpen && (
          <div className="md:hidden bg-white border-b p-4 space-y-2 animate-in slide-in-from-top">
            <NavItem id="home" icon={Home} label="Beranda" />
            <NavItem id="profil" icon={Info} label="Profil" />
            <NavItem id="layanan" icon={FileText} label="Layanan" />
            <NavItem id="ai" icon={Bot} label="Asisten AI" />
          </div>
        )}
      </header>

      {/* Main Content */}
      <main className="flex-grow max-w-7xl mx-auto w-full p-4 md:p-6">
        
        {activeTab === 'home' && (
          <div className="space-y-8 animate-in fade-in duration-500">
            {/* Hero Section */}
            <section className="relative rounded-3xl overflow-hidden h-[400px] flex items-center">
              <div className="absolute inset-0 bg-gradient-to-r from-emerald-900/90 to-transparent z-10" />
              <img 
                src="https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&q=80&w=1200" 
                alt="Desa" 
                className="absolute inset-0 w-full h-full object-cover"
              />
              <div className="relative z-20 px-8 md:px-12 max-w-2xl text-white">
                <h2 className="text-4xl md:text-5xl font-bold mb-4">Membangun Desa, Menyongsong Masa Depan.</h2>
                <p className="text-lg opacity-90 mb-6">Integrasi teknologi untuk pelayanan publik yang lebih cepat, transparan, dan akuntabel.</p>
                <button onClick={() => setActiveTab('ai')} className="bg-white text-emerald-700 font-bold py-3 px-8 rounded-full shadow-lg hover:bg-emerald-50 transition-colors">
                  Tanya Asisten AI
                </button>
              </div>
            </section>

            {/* Stats */}
            <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
              {[
                { label: 'Penduduk', val: '2.453', icon: Users, color: 'bg-blue-500' },
                { label: 'Luas Wilayah', val: '142 Ha', icon: MapPin, color: 'bg-emerald-500' },
                { label: 'UMKM Aktif', val: '48', icon: TrendingUp, color: 'bg-amber-500' },
                { label: 'Index Digital', val: 'Baik', icon: ShieldCheck, color: 'bg-purple-500' },
              ].map((stat, i) => (
                <div key={i} className="bg-white p-6 rounded-2xl shadow-sm border border-slate-100">
                  <stat.icon className="text-slate-400 mb-2" size={24} />
                  <p className="text-2xl font-bold">{stat.val}</p>
                  <p className="text-sm text-slate-500 font-medium">{stat.label}</p>
                </div>
              ))}
            </div>

            {/* Quick Links */}
            <section className="grid md:grid-cols-2 gap-6">
              <div className="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm">
                <h3 className="text-xl font-bold mb-4">Pengumuman Terbaru</h3>
                <ul className="space-y-4">
                  {[1, 2, 3].map((_, i) => (
                    <li key={i} className="flex gap-4 items-start pb-4 border-b border-slate-50 last:border-0">
                      <div className="bg-emerald-100 text-emerald-700 p-2 rounded-lg text-xs font-bold shrink-0">
                        24 FEB
                      </div>
                      <div>
                        <h4 className="font-semibold text-slate-800">Penyaluran BLT Dana Desa Tahap I</h4>
                        <p className="text-sm text-slate-500">Pelaksanaan akan dilakukan di Balai Desa mulai pukul 08.00 WIB...</p>
                      </div>
                    </li>
                  ))}
                </ul>
              </div>
              <div className="bg-emerald-900 text-white p-8 rounded-3xl shadow-xl flex flex-col justify-between">
                <div>
                  <h3 className="text-xl font-bold mb-4">Transparansi Anggaran 2024</h3>
                  <div className="space-y-4">
                    <div>
                      <div className="flex justify-between text-sm mb-1">
                        <span>Pembangunan Infrastruktur</span>
                        <span>75%</span>
                      </div>
                      <div className="w-full bg-emerald-800 rounded-full h-2">
                        <div className="bg-emerald-400 h-2 rounded-full w-[75%]"></div>
                      </div>
                    </div>
                    <div>
                      <div className="flex justify-between text-sm mb-1">
                        <span>Pemberdayaan Masyarakat</span>
                        <span>40%</span>
                      </div>
                      <div className="w-full bg-emerald-800 rounded-full h-2">
                        <div className="bg-emerald-400 h-2 rounded-full w-[40%]"></div>
                      </div>
                    </div>
                  </div>
                </div>
                <button className="mt-8 border border-emerald-700 py-2 rounded-xl hover:bg-emerald-800 transition-colors">
                  Lihat Detail Laporan
                </button>
              </div>
            </section>
          </div>
        )}

        {activeTab === 'profil' && (
          <div className="max-w-4xl mx-auto space-y-8 animate-in slide-in-from-bottom-4">
            <div className="bg-white p-8 rounded-3xl shadow-sm border">
              <h2 className="text-3xl font-bold text-emerald-900 mb-6 italic">"Guyub Rukun Mbangun Desa"</h2>
              <div className="prose prose-slate">
                <h3 className="text-xl font-bold">Sejarah Singkat</h3>
                <p className="text-slate-600 leading-relaxed">
                  Desa ini didirikan pada tahun 1920, bermula dari pemukiman agraris di lereng bukit. Seiring waktu, desa berkembang menjadi pusat perdagangan lokal dengan komoditas unggulan kopi dan rempah-rempah.
                </p>
                <div className="grid md:grid-cols-2 gap-8 mt-8">
                  <div className="bg-slate-50 p-6 rounded-2xl">
                    <h4 className="font-bold text-emerald-700 mb-2">Visi</h4>
                    <p className="text-sm">Mewujudkan desa yang mandiri, berbudaya, dan terdepan dalam inovasi teknologi pada tahun 2029.</p>
                  </div>
                  <div className="bg-slate-50 p-6 rounded-2xl">
                    <h4 className="font-bold text-emerald-700 mb-2">Misi</h4>
                    <ul className="text-sm list-disc list-inside space-y-1">
                      <li>Optimalisasi pelayanan publik digital</li>
                      <li>Peningkatan kapasitas UMKM desa</li>
                      <li>Pelestarian lingkungan hidup</li>
                    </ul>
                  </div>
                </div>
              </div>
            </div>

            <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
               <div className="bg-white p-6 rounded-2xl border text-center">
                  <div className="w-20 h-20 bg-emerald-100 rounded-full mx-auto mb-4 flex items-center justify-center text-emerald-600">
                    <Users size={32} />
                  </div>
                  <h4 className="font-bold">Kepala Desa</h4>
                  <p className="text-sm text-slate-500">Drs. Ahmad Subarjo</p>
               </div>
               <div className="bg-white p-6 rounded-2xl border text-center">
                  <div className="w-20 h-20 bg-emerald-100 rounded-full mx-auto mb-4 flex items-center justify-center text-emerald-600">
                    <ShieldCheck size={32} />
                  </div>
                  <h4 className="font-bold">Sekretaris</h4>
                  <p className="text-sm text-slate-500">Siti Aminah, S.Kom</p>
               </div>
               <div className="bg-white p-6 rounded-2xl border text-center">
                  <div className="w-20 h-20 bg-emerald-100 rounded-full mx-auto mb-4 flex items-center justify-center text-emerald-600">
                    <TrendingUp size={32} />
                  </div>
                  <h4 className="font-bold">Ketua BPD</h4>
                  <p className="text-sm text-slate-500">H. Ridwan Malik</p>
               </div>
            </div>
          </div>
        )}

        {activeTab === 'layanan' && (
          <div className="grid md:grid-cols-3 gap-6 animate-in zoom-in-95">
            {[
              { title: 'Surat Keterangan Usaha', desc: 'Syarat: Fotokopi KTP & KK, Pengantar RT.' },
              { title: 'Pindah Domisili', desc: 'Syarat: Surat pengantar desa asal, KK asli.' },
              { title: 'Akte Kelahiran', desc: 'Syarat: Surat kenal lahir, Buku Nikah.' },
              { title: 'Kartu Keluarga Baru', desc: 'Syarat: Ijazah/Akte, Surat Nikah.' },
              { title: 'Surat Tidak Mampu', desc: 'Syarat: Rekomendasi RT/RW, Foto rumah.' },
              { title: 'Layanan Pengaduan', desc: 'Laporkan masalah infrastruktur atau sosial.' },
            ].map((item, i) => (
              <div key={i} className="bg-white p-6 rounded-2xl border-2 border-transparent hover:border-emerald-200 transition-all cursor-pointer group shadow-sm hover:shadow-md">
                <div className="w-12 h-12 bg-emerald-50 rounded-xl flex items-center justify-center text-emerald-600 mb-4 group-hover:bg-emerald-600 group-hover:text-white transition-colors">
                  <FileText size={24} />
                </div>
                <h3 className="font-bold text-lg mb-2">{item.title}</h3>
                <p className="text-sm text-slate-500 mb-4">{item.desc}</p>
                <button className="text-emerald-600 text-sm font-bold flex items-center gap-1 group-hover:gap-2 transition-all">
                  Ajukan Sekarang <Send size={14} />
                </button>
              </div>
            ))}
          </div>
        )}

        {activeTab === 'ai' && (
          <div className="max-w-4xl mx-auto h-[70vh] flex flex-col bg-white rounded-3xl shadow-xl overflow-hidden border border-slate-100 animate-in slide-in-from-bottom-8">
            <div className="bg-emerald-900 p-4 text-white flex items-center justify-between">
              <div className="flex items-center gap-3">
                <div className="w-10 h-10 bg-emerald-700 rounded-full flex items-center justify-center">
                  <Bot />
                </div>
                <div>
                  <h3 className="font-bold">Asisten Digital Desa</h3>
                  <p className="text-xs text-emerald-300">Online | Didukung oleh Gemini AI</p>
                </div>
              </div>
              <div className="text-[10px] bg-emerald-800 px-2 py-1 rounded-md uppercase tracking-widest font-bold">
                BETA v2.5
              </div>
            </div>

            <div className="flex-grow overflow-y-auto p-6 space-y-4 bg-slate-50">
              {chatHistory.map((msg, i) => (
                <div key={i} className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                  <div className={`max-w-[80%] p-4 rounded-2xl shadow-sm ${
                    msg.role === 'user' 
                    ? 'bg-emerald-600 text-white rounded-tr-none' 
                    : 'bg-white text-slate-800 rounded-tl-none border border-slate-200'
                  }`}>
                    <p className="text-sm leading-relaxed whitespace-pre-wrap">{msg.text}</p>
                  </div>
                </div>
              ))}
              {isTyping && (
                <div className="flex justify-start">
                  <div className="bg-white p-4 rounded-2xl rounded-tl-none border flex items-center gap-2">
                    <Loader2 size={18} className="animate-spin text-emerald-600" />
                    <span className="text-sm text-slate-400">Asisten sedang mengetik...</span>
                  </div>
                </div>
              )}
              <div ref={chatEndRef} />
            </div>

            <form onSubmit={handleSendMessage} className="p-4 bg-white border-t flex gap-2">
              <input
                type="text"
                value={chatInput}
                onChange={(e) => setChatInput(e.target.value)}
                placeholder="Tanyakan tentang syarat KTP, dana desa, atau sejarah..."
                className="flex-grow p-3 bg-slate-100 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500 transition-all"
              />
              <button 
                type="submit" 
                disabled={isTyping}
                className="bg-emerald-600 text-white p-3 rounded-xl hover:bg-emerald-700 disabled:opacity-50 transition-colors"
              >
                <Send size={20} />
              </button>
            </form>
          </div>
        )}
      </main>

      {/* Footer */}
      <footer className="bg-slate-900 text-slate-400 py-12 px-4 mt-12">
        <div className="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-4 gap-8">
          <div className="col-span-1 md:col-span-1">
            <div className="flex items-center space-x-2 text-white mb-4">
              <ShieldCheck size={24} className="text-emerald-500" />
              <span className="font-bold text-xl">Desa Mandiri</span>
            </div>
            <p className="text-sm">Menuju desa digital yang mandiri dan kompetitif di era industri 4.0.</p>
          </div>
          <div>
            <h4 className="text-white font-bold mb-4 uppercase text-xs tracking-widest">Kontak Kami</h4>
            <div className="space-y-2 text-sm">
              <p className="flex items-center gap-2"><MapPin size={16} /> Jl. Raya Desa No. 01, Kec. Digital</p>
              <p className="flex items-center gap-2"><Phone size={16} /> (021) 555-0123</p>
              <p className="flex items-center gap-2"><Mail size={16} /> admin@desa-mandiri.go.id</p>
            </div>
          </div>
          <div>
            <h4 className="text-white font-bold mb-4 uppercase text-xs tracking-widest">Tautan Cepat</h4>
            <ul className="text-sm space-y-2">
              <li><a href="#" className="hover:text-emerald-500 transition-colors">Portal Kemendesa</a></li>
              <li><a href="#" className="hover:text-emerald-500 transition-colors">Transparansi Dana</a></li>
              <li><a href="#" className="hover:text-emerald-500 transition-colors">Statistik Desa</a></li>
            </ul>
          </div>
          <div>
             <h4 className="text-white font-bold mb-4 uppercase text-xs tracking-widest">Media Sosial</h4>
             <div className="flex gap-4">
                <div className="w-8 h-8 bg-slate-800 rounded-full flex items-center justify-center hover:bg-emerald-600 transition-colors cursor-pointer">f</div>
                <div className="w-8 h-8 bg-slate-800 rounded-full flex items-center justify-center hover:bg-emerald-600 transition-colors cursor-pointer">i</div>
                <div className="w-8 h-8 bg-slate-800 rounded-full flex items-center justify-center hover:bg-emerald-600 transition-colors cursor-pointer">x</div>
             </div>
          </div>
        </div>
        <div className="max-w-7xl mx-auto border-t border-slate-800 mt-12 pt-8 text-center text-xs">
          <p>&copy; 2024 Platform Digitalisasi Desa Mandiri. Seluruh hak cipta dilindungi.</p>
        </div>
      </footer>
    </div>
  );
};

export default App;
