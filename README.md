import React, { useEffect, useState, useRef } from "react";
export default function App() {
  // Simple routing state: home, feed, about, profile, contact
  const [route, setRoute] = useState("home");

  // UI state
  const [showLogin, setShowLogin] = useState(false);
  const [showSignup, setShowSignup] = useState(false);
  const [showSettings, setShowSettings] = useState(false);
  const [query, setQuery] = useState("");
  const [currentUser, setCurrentUser] = useState(() => {
    try {
      return JSON.parse(localStorage.getItem("istg_user")) || null;
    } catch (e) {
      return null;
    }
  });

  // Posts stored in localStorage for prototype
  const [posts, setPosts] = useState(() => {
    try {
      return JSON.parse(localStorage.getItem("istg_posts")) || samplePosts();
    } catch (e) {
      return samplePosts();
    }
  });

  // For posting safety: simple rate limit (ms)
  const POST_COOLDOWN_MS = 10_000; // 10 seconds between posts in this client prototype
  const lastPostAt = useRef(Number(localStorage.getItem("istg_last_post_at") || 0));

  // Local moderation: naive profanity list (client-side only). Server-side moderation REQUIRED for prod.
  const PROFANITY = ["badword", "otherbadword"]; // add words you want blocked

  useEffect(() => {
    localStorage.setItem("istg_posts", JSON.stringify(posts));
  }, [posts]);

  useEffect(() => {
    localStorage.setItem("istg_user", JSON.stringify(currentUser));
  }, [currentUser]);

  // small helpers
  function samplePosts() {
    return [
      {
        id: "p1",
        text: "To the one who sits beside me in class — you make boring lectures better.",
        likes: 6,
        comments: 2,
        createdAt: Date.now() - 1000 * 60 * 60,
        addressedTo: "@someone",
      },
      {
        id: "p2",
        text: "I miss the old library. The smell of books is home.",
        likes: 4,
        comments: 1,
        createdAt: Date.now() - 1000 * 60 * 60 * 12,
        addressedTo: null,
      },
    ];
  }

  function sanitizeText(input) {
    // very naive sanitizer for demo: strip script tags and limit length
    const stripped = input.replace(/<\/?script[^>]*>/gi, "");
    return stripped.slice(0, 1000);
  }

  function containsProfanity(input) {
    const lowered = input.toLowerCase();
    return PROFANITY.some((w) => lowered.includes(w));
  }

  function canPostNow() {
    return Date.now() - lastPostAt.current >= POST_COOLDOWN_MS;
  }

  function handleAddPost(text, addressedTo = null) {
    const clean = sanitizeText(text).trim();
    if (!clean) return { ok: false, message: "Post is empty." };
    if (containsProfanity(clean)) return { ok: false, message: "Post blocked by content filters." };
    if (!canPostNow()) return { ok: false, message: "You're posting too fast — please wait a moment." };

    const newPost = {
      id: "p_" + Math.random().toString(36).slice(2, 9),
      text: clean,
      likes: 0,
      comments: 0,
      createdAt: Date.now(),
      addressedTo,
    };
    setPosts((p) => [newPost, ...p]);
    lastPostAt.current = Date.now();
    localStorage.setItem("istg_last_post_at", String(lastPostAt.current));
    return { ok: true };
  }

  function handleLike(postId) {
    setPosts((p) => p.map((x) => (x.id === postId ? { ...x, likes: x.likes + 1 } : x)));
  }

  function handleSearch() {
    setRoute("feed");
  }

  function handleLogout() {
    setCurrentUser(null);
    localStorage.removeItem("istg_user");
  }

  // Simple anonymous signup/login: we don't collect email/password in this prototype.
  function handleSignup(username) {
    const user = { id: "u_" + Math.random().toString(36).slice(2, 8), name: username || "Anon" };
    setCurrentUser(user);
    setShowSignup(false);
    setShowLogin(false);
  }

  function handleLogin(username) {
    // In production: implement secure auth (no localStorage plain tokens), CAPTCHA, and server validation.
    handleSignup(username);
  }

  // UI pieces
  return (
    <div className="min-h-screen bg-gradient-to-b from-purple-800 via-purple-700 to-purple-900 text-slate-100 font-sans">
      {/* vintage sticker background: using repeated SVG sticker elements via CSS classes */}
      <div className="absolute inset-0 opacity-20 pointer-events-none bg-[url('data:image/svg+xml;utf8,<svg xmlns=\"http://www.w3.org/2000/svg\" width=\"400\" height=\"400\"><text x=\"20\" y=\"40\" font-size=\"24\" fill=\"#F3E8FF\">✿</text><text x=\"140\" y=\"160\" font-size=\"36\" fill=\"#EDD5FF\">✧</text><text x=\"260\" y=\"320\" font-size=\"20\" fill=\"#FDE68A\">♪</text></svg>')]"></div>

      <div className="max-w-5xl mx-auto relative z-10 p-6">
        {/* Header */}
        <header className="flex items-center justify-between mb-6">
          <div className="flex items-center gap-4">
            <div className="w-14 h-14 bg-gradient-to-br from-pink-400 to-amber-300 rounded-2xl flex items-center justify-center text-purple-900 font-bold text-xl shadow-lg">iStG</div>
            <div>
              <h1 className="text-2xl font-extrabold tracking-tight">Confess it on <span className="text-amber-200">iStG</span>. Anonymously. Right here. Right now.</h1>
              <p className="text-sm text-amber-100/80">A playful, safe space to share thoughts — stickers encouraged.</p>
            </div>
          </div>

          <nav className="flex items-center gap-3">
            <NavButton active={route === "home"} onClick={() => setRoute("home")} label="Home" />
            <NavButton active={route === "feed"} onClick={() => setRoute("feed")} label="Feed" />
            <NavButton active={route === "about"} onClick={() => setRoute("about")} label="About" />
            <NavButton active={route === "profile"} onClick={() => setRoute("profile")} label="Profile" />
            <NavButton active={route === "contact"} onClick={() => setRoute("contact")} label="Contact" />

            <div className="flex items-center gap-2">
              <button
                onClick={() => setShowSettings(true)}
                className="px-3 py-1 rounded-full bg-purple-600/60 hover:bg-purple-500 transition"
              >
                Settings
              </button>
              <input
                value={query}
                onChange={(e) => setQuery(e.target.value)}
                placeholder="Search confessions..."
                className="px-3 py-1 rounded-full bg-white/10 placeholder:text-white/50"
              />
              <button onClick={handleSearch} className="px-3 py-1 rounded-full bg-amber-300 text-purple-900 font-semibold">Search</button>
            </div>

            {currentUser ? (
              <div className="flex items-center gap-2">
                <div className="text-sm">{currentUser.name}</div>
                <button onClick={handleLogout} className="px-3 py-1 rounded-full bg-red-500/80">Logout</button>
              </div>
            ) : (
              <div className="flex items-center gap-2">
                <button onClick={() => setShowLogin(true)} className="px-3 py-1 rounded-full bg-emerald-400 text-purple-900 font-semibold">Log in</button>
                <button onClick={() => setShowSignup(true)} className="px-3 py-1 rounded-full bg-amber-300 text-purple-900 font-semibold">Sign up</button>
              </div>
            )}
          </nav>
        </header>

        {/* Main content area */}
        <main className="grid grid-cols-1 md:grid-cols-3 gap-6">
          <section className="md:col-span-2">
            {route === "home" && <HomeView onAddPost={handleAddPost} openSignup={() => setShowSignup(true)} />}
            {route === "feed" && (
              <FeedView posts={posts.filter((p) => p.text.toLowerCase().includes(query.toLowerCase()))} onLike={handleLike} />
            )}
            {route === "about" && <AboutView />}
            {route === "profile" && <ProfileView user={currentUser} posts={posts} />}
            {route === "contact" && <ContactView />}
          </section>

          <aside className="md:col-span-1">
            <div className="bg-white/5 rounded-2xl p-4 shadow-lg">
              <h3 className="font-bold text-lg mb-2">Locker Wall</h3>
              <p className="text-sm mb-3">A small curated wall of stickers and tips for staying safe online.</p>

              <ul className="space-y-2 text-sm">
                <li>• Stay anonymous: choose a nickname.</li>
                <li>• No doxxing — we remove personal info.</li>
                <li>• Be kind: hate speech is not allowed.</li>
                <li>• Use report buttons for unsafe content.</li>
              </ul>
            </div>

            <div className="mt-4 bg-white/5 rounded-2xl p-4 shadow-lg">
              <h4 className="font-semibold">Trending stickers</h4>
              <div className="flex gap-2 mt-3 flex-wrap">
                {Array.from({ length: 8 }).map((_, i) => (
                  <div key={i} className="px-3 py-1 bg-amber-200/20 rounded-full text-xs">✿ sticker {i + 1}</div>
                ))}
              </div>
            </div>
          </aside>
        </main>

        {/* Footer */}
        <footer className="mt-8 text-center text-sm text-white/60">iStG prototype — playful, anonymous confessions. For production, add server-side moderation & secure auth.</footer>
      </div>

      {/* Modals */}
      {showLogin && <LoginModal onClose={() => setShowLogin(false)} onLogin={handleLogin} />}
      {showSignup && <SignupModal onClose={() => setShowSignup(false)} onSignup={handleSignup} />}
      {showSettings && <SettingsModal onClose={() => setShowSettings(false)} />}
    </div>
  );
}

/* ---------------------- Reusable components ---------------------- */
function NavButton({ label, onClick, active }) {
  return (
    <button
      onClick={onClick}
      className={`px-3 py-1 rounded-full ${active ? "bg-amber-300 text-purple-900 font-semibold" : "bg-white/5 hover:bg-white/10"}`}
    >
      {label}
    </button>
  );
}

function HomeView({ onAddPost, openSignup }) {
  const [text, setText] = useState("");
  const [notice, setNotice] = useState(null);

  function submit() {
    const res = onAddPost(text);
    if (!res.ok) {
      setNotice(res.message);
    } else {
      setText("");
      setNotice("Posted anonymously — others will see it shortly!");
      setTimeout(() => setNotice(null), 3000);
    }
  }

  return (
    <div>
      <div className="bg-white/5 rounded-2xl p-4 mb-6 shadow-lg">
        <h2 className="text-xl font-bold">Share something — anonymously</h2>
        <p className="text-sm text-white/70 mb-3">Short, sweet, and safe. Keep it kind.</p>

        <textarea
          value={text}
          onChange={(e) => setText(e.target.value)}
          rows={4}
          className="w-full bg-white/6 p-3 rounded-lg placeholder:text-white/50"
          placeholder="Write your confession, note, or shoutout..."
        />

        <div className="mt-3 flex items-center gap-3">
          <button onClick={submit} className="px-4 py-2 rounded-2xl bg-amber-300 text-purple-900 font-semibold">Post</button>
          <button onClick={openSignup} className="px-4 py-2 rounded-2xl bg-white/5">Sign up to get more features</button>
          {notice && <div className="text-sm text-amber-100/90">{notice}</div>}
        </div>
      </div>

      <div className="space-y-3">
        <h3 className="text-lg font-semibold">Latest confessions</h3>
        <FeedPreview />
      </div>
    </div>
  );
}

function FeedView({ posts, onLike }) {
  if (!posts.length) return <div className="bg-white/5 rounded-2xl p-6">No confessions yet. Be the first!</div>;
  return (
    <div className="space-y-4">
      {posts.map((p) => (
        <article key={p.id} className="bg-white/5 p-4 rounded-2xl shadow-sm">
          <div className="flex items-center justify-between">
            <div className="text-sm text-amber-100/90">{p.addressedTo || "To the world"}</div>
            <div className="text-xs text-white/60">{timeAgo(p.createdAt)}</div>
          </div>
          <p className="mt-2 text-sm">{p.text}</p>
          <div className="mt-3 flex items-center gap-3">
            <button onClick={() => onLike(p.id)} className="px-2 py-1 bg-white/7 rounded-full">❤ {p.likes}</button>
            <button className="px-2 py-1 bg-white/7 rounded-full">💬 {p.comments}</button>
            <button className="px-2 py-1 bg-white/7 rounded-full">↗ Share</button>
          </div>
        </article>
      ))}
    </div>
  );
}

function FeedPreview() {
  const posts = JSON.parse(localStorage.getItem("istg_posts") || "[]");
  const preview = posts.slice(0, 3);
  return (
    <div className="space-y-3">
      {preview.map((p) => (
        <div key={p.id} className="bg-white/4 p-3 rounded-lg">
          <div className="text-xs text-white/60">{p.addressedTo || "To someone"} • {timeAgo(p.createdAt)}</div>
          <div className="mt-1 text-sm">{p.text}</div>
        </div>
      ))}
    </div>
  );
}

function AboutView() {
  return (
    <div className="bg-white/5 rounded-2xl p-6 shadow-lg">
      <h2 className="text-xl font-bold mb-2">About iStG</h2>
      <p className="text-sm mb-4">iStG is a prototype for a playful, anonymous confession board with a vintage stickers aesthetic. It's built as a safe space to share.</p>

      <h3 className="font-semibold">Safety first</h3>
      <ul className="list-disc ml-5 text-sm mt-2 space-y-1">
        <li>Client-side filters are in place but not sufficient for production.</li>
        <li>Server-side moderation, rate-limiting, user reporting, and legal compliance are required for launch.</li>
      </ul>
    </div>
  );
}

function ProfileView({ user, posts }) {
  if (!user) return <div className="bg-white/5 rounded-2xl p-6">You are not signed in. Sign up to customize your profile.</div>;
  const userPosts = posts.filter((p) => false); // anonymous prototype: posts aren't linked to users
  return (
    <div className="bg-white/5 rounded-2xl p-6">
      <h2 className="text-lg font-bold">{user.name}'s profile</h2>
      <p className="text-sm text-white/70">Anonymous mode — we don't tie posts to your profile in this prototype.</p>

      <div className="mt-4">
        <h4 className="font-semibold">Your posts (private)</h4>
        <div className="text-sm">In a full version, you'd see posts you claimed or drafts here.</div>
      </div>
    </div>
  );
}

function ContactView() {
  return (
    <div className="bg-white/5 rounded-2xl p-6">
      <h2 className="text-lg font-bold">Contact</h2>
      <p className="text-sm">This is a prototype. For support or safety concerns, implement a proper support channel and moderation team in production.</p>
    </div>
  );
}

/* ---------------------- Modals ---------------------- */
function Modal({ title, children, onClose }) {
  return (
    <div className="fixed inset-0 z-40 flex items-center justify-center p-4">
      <div className="absolute inset-0 bg-black/60" onClick={onClose}></div>
      <div className="bg-purple-900/95 rounded-2xl p-6 relative z-50 w-full max-w-md shadow-2xl">
        <div className="flex items-center justify-between mb-4">
          <h3 className="font-bold text-lg">{title}</h3>
          <button onClick={onClose} className="px-2 py-1 bg-white/5 rounded-full">✕</button>
        </div>
        {children}
      </div>
    </div>
  );
}

function LoginModal({ onClose, onLogin }) {
  const [name, setName] = useState("");
  return (
    <Modal title="Log in (anonymous)" onClose={onClose}>
      <p className="text-sm mb-3">Pick a display name — you'll remain anonymous to others unless you choose otherwise.</p>
      <input value={name} onChange={(e) => setName(e.target.value)} placeholder="Nickname (optional)" className="w-full p-2 rounded-lg bg-white/6 mb-3" />
      <div className="flex justify-end gap-2">
        <button onClick={() => { onLogin(name || "Anon"); }} className="px-4 py-2 bg-amber-300 text-purple-900 rounded-2xl">Log in</button>
      </div>
    </Modal>
  );
}

function SignupModal({ onClose, onSignup }) {
  const [name, setName] = useState("");
  return (
    <Modal title="Sign up (anonymous)" onClose={onClose}>
      <p className="text-sm mb-3">Create an anonymous handle. For production, collect and verify only what you need, and store securely.</p>
      <input value={name} onChange={(e) => setName(e.target.value)} placeholder="Nickname (optional)" className="w-full p-2 rounded-lg bg-white/6 mb-3" />
      <div className="flex justify-end gap-2">
        <button onClick={() => { onSignup(name || "Anon"); }} className="px-4 py-2 bg-emerald-400 text-purple-900 rounded-2xl">Sign up</button>
      </div>
    </Modal>
  );
}

function SettingsModal({ onClose }) {
  const [safetyOn, setSafetyOn] = useState(true);
  return (
    <Modal title="Settings" onClose={onClose}>
      <div className="space-y-3">
        <div className="flex items-center justify-between">
          <div>
            <div className="font-semibold">Safety filters</div>
            <div className="text-sm text-white/70">Enable client-side content filters (prototype only).</div>
          </div>
          <input type="checkbox" checked={safetyOn} onChange={() => setSafetyOn(!safetyOn)} className="w-5 h-5" />
        </div>

        <div className="text-sm text-white/60">Important: client-side safety is useful for demos but not enough. In production, you must implement:
          <ul className="list-disc ml-5 mt-2">
            <li>Server-side content moderation pipelines</li>
            <li>Human review & appeals</li>
            <li>Rate-limiting, abuse detection, captcha</li>
            <li>Privacy-preserving logs for safety teams</li>
          </ul>
        </div>

        <div className="flex justify-end">
          <button onClick={onClose} className="px-4 py-2 bg-white/5 rounded-2xl">Done</button>
        </div>
      </div>
    </Modal>
  );
}

/* ---------------------- Utilities ---------------------- */
function timeAgo(ts) {
  const s = Math.floor((Date.now() - ts) / 1000);
  if (s < 60) return `${s}s`;
  const m = Math.floor(s / 60);
  if (m < 60) return `${m}m`;
  const h = Math.floor(m / 60);
  if (h < 24) return `${h}h`;
  const d = Math.floor(h / 24);
  return `${d}d`;
}
