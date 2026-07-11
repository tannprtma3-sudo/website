<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Alexsa Official - Link Bio (JS Version)</title>
<style>
  :root {
    --bg-dark: #0b0d12;
    --card-bg: rgba(255,255,255,0.06);
    --card-border: rgba(255,255,255,0.12);
    --card-hover: rgba(255,255,255,0.12);
    --text-main: #f5f6fa;
    --text-sub: rgba(245,246,250,0.55);
    --accent: #38bdf8;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background-color: var(--bg-dark);
    color: var(--text-main);
    min-height: 100vh;
    display: flex;
    justify-content: center;
  }
  .background {
    position: fixed;
    inset: 0;
    overflow: hidden;
    filter: brightness(0.35) saturate(0.9);
    z-index: 0;
  }
  .background video {
    position: absolute;
    top: 50%;
    left: 50%;
    min-width: 100%;
    min-height: 100%;
    width: auto;
    height: auto;
    transform: translate(-50%, -50%);
    object-fit: cover;
  }
  .page {
    position: relative;
    z-index: 1;
    width: 100%;
    max-width: 420px;
    padding: 48px 20px 60px;
    text-align: center;
  }
  .avatar-wrap {
    width: 120px;
    height: 120px;
    margin: 0 auto 20px;
    border-radius: 50%;
    padding: 4px;
    background: radial-gradient(circle at center, var(--accent), transparent 70%);
    box-shadow: 0 0 25px rgba(56,189,248,0.6);
  }
  .avatar-wrap img {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    object-fit: cover;
    display: block;
    background: #111;
  }
  .name {
    font-size: 26px;
    font-weight: 700;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    margin: 0 0 6px;
  }
  .badge { display: inline-flex; align-items: center; justify-content: center; width: 20px; height: 20px; flex-shrink: 0; }
  .badge svg { width: 100%; height: 100%; display: block; }
  .role { font-size: 14px; color: var(--text-sub); margin: 0 0 2px; }
  .tagline { font-size: 13px; color: var(--text-sub); margin: 0 0 32px; }
  .links { display: flex; flex-direction: column; gap: 14px; }
  .link-item {
    display: flex;
    align-items: center;
    gap: 14px;
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    border-radius: 16px;
    padding: 14px 18px;
    text-decoration: none;
    color: var(--text-main);
    transition: background 0.2s ease, transform 0.15s ease;
  }
  .link-item:hover { background: var(--card-hover); transform: translateY(-2px); }
  .link-icon {
    width: 36px;
    height: 36px;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 18px;
    flex-shrink: 0;
    overflow: hidden;
  }
  .link-icon img { width: 100%; height: 100%; object-fit: cover; }
  .link-label { flex: 1; text-align: left; font-weight: 600; font-size: 15px; }
  .chevron { color: var(--text-sub); font-size: 16px; }
  .footer {
    margin-top: 40px;
    font-size: 11px;
    letter-spacing: 1px;
    color: rgba(56,189,248,0.5);
    text-transform: uppercase;
  }
  .music-toggle {
    position: fixed;
    bottom: 20px;
    right: 20px;
    z-index: 2;
    width: 48px;
    height: 48px;
    border-radius: 50%;
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    color: var(--text-main);
    font-size: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
  }
</style>
</head>
<body>

<div class="background" id="bg"></div>

<div class="page">
  <div class="avatar-wrap">
    <img id="avatarImg" src="" alt="Foto Profil">
  </div>
  <h1 class="name" id="nameText"></h1>
  <p class="role" id="roleText"></p>
  <p class="tagline" id="taglineText"></p>

  <div class="links" id="linksContainer"></div>

  <p class="footer" id="footerText"></p>
</div>

<button class="music-toggle" id="musicToggle" title="Play/Pause Musik">🎵</button>

<script>
const CONFIG = {
  background: "https://files.catbox.moe/c9ywc7.mp4",
  avatar: "https://files.catbox.moe/xzmhdq.jpg",
  name: "Alexsa Official",
  verifiedBadge: true, 
  role: "Cyber Security | Tech enthusiast",
  tagline: "Building modern innovation in the world of emerging technology",
  footer: "Made with @AlexsaLyora",
  music: "https://files.catbox.moe/7z8eiz.mp3",
  musicAutoplay: true, 
  musicLoop: true,     

  links: [
    { label: "Instagram", url: "https://instagram.co/thannoffc21", icon: "image", value: "https://files.catbox.moe/m9h5h7.jpg", bgColor: "#facc15" },
    { label: "Github", url: "https://github.com/tannprtma3-sudo", icon: "image", value: "https://files.catbox.moe/vlcs5x.jpg", bgColor: "#000000" },
    { label: "TikTok", url: "https://tiktok.com/@alexsa4you", icon: "image", value: "https://files.catbox.moe/6p1315.jpg", bgColor: "#000000" },
    { label: "YouTube", url: "https://www.youtube.com/@AlexsaOfficial21", icon: "image", value: "https://files.catbox.moe/yqcpan.jpg", bgColor: "#ff0000" },
    { label: "WhatsApp", url: "https://wa.me/628981874512", icon: "image", value: "https://files.catbox.moe/b4kmpy.jpg", bgColor: "#25D366" },
    { label: "Telegram Channel", url: "https://t.me/+sjvTGh7yxadjMDU1", icon: "image", value: "https://files.catbox.moe/b6px81.jpg", bgColor: "#25D366" },
    { label: "Telegram", url: "https://t.me/AlexsaOfficial", icon: "image", value: "https://files.catbox.moe/yoz4lf.png", bgColor: "#229ED9" }
  ]
};

// Inisialisasi Konten Halaman
const bgContainer = document.getElementById("bg");
bgContainer.innerHTML = `<video autoplay muted loop playsinline><source src="${CONFIG.background}" type="video/mp4"></video>`;
document.getElementById("avatarImg").src = CONFIG.avatar;
const VERIFIED_BADGE_SVG = `
<span class="badge" title="Akun Terverifikasi">
  <svg viewBox="0 0 22 22" xmlns="http://www.w3.org/2000/svg">
    <path fill="#38bdf8" d="M21.5 11c0-1.5-.9-2.8-2.2-3.4.3-1.4-.1-2.9-1.2-4-1.1-1.1-2.6-1.5-4-1.2C13.5.9 12.2 0 10.7 0S8 .9 7.3 2.4c-1.4-.3-2.9.1-4 1.2-1.1 1.1-1.5 2.6-1.2 4C.9 8.2 0 9.5 0 11s.9 2.8 2.2 3.4c-.3 1.4.1 2.9 1.2 4 1.1 1.1 2.6 1.5 4 1.2.7 1.5 2 2.4 3.5 2.4s2.8-.9 3.4-2.4c1.4.3 2.9-.1 4-1.2 1.1-1.1 1.5-2.6 1.2-4 1.4-.6 2.3-1.9 2.3-3.4z"/>
    <path fill="#ffffff" d="M9.3 15.3 5.6 11.6l1.4-1.4 2.3 2.3 5.4-5.4 1.4 1.4z"/>
  </svg>
</span>`;
document.getElementById("nameText").innerHTML = CONFIG.name + (CONFIG.verifiedBadge ? VERIFIED_BADGE_SVG : '');
document.getElementById("roleText").textContent = CONFIG.role;
document.getElementById("taglineText").textContent = CONFIG.tagline;
document.getElementById("footerText").textContent = CONFIG.footer;

const container = document.getElementById("linksContainer");
CONFIG.links.forEach(link => {
  const a = document.createElement("a");
  a.className = "link-item";
  a.href = link.url; a.target = "_blank"; a.rel = "noopener noreferrer";

  const iconDiv = document.createElement("div");
  iconDiv.className = "link-icon"; iconDiv.style.background = link.bgColor || "#333";

  if (link.icon === "image") {
    const img = document.createElement("img"); img.src = link.value; img.alt = link.label;
    iconDiv.appendChild(img);
  } else {
    iconDiv.textContent = link.value;
  }

  const labelSpan = document.createElement("span"); labelSpan.className = "link-label"; labelSpan.textContent = link.label;
  const chevron = document.createElement("span"); chevron.className = "chevron"; chevron.textContent = "›";

  a.appendChild(iconDiv); a.appendChild(labelSpan); a.appendChild(chevron);
  container.appendChild(a);
});

/* =========================================================
   PERBAIKAN FITUR MUSIK AUTOPLAY (Muted & Unmute on Interaction)
   ========================================================= */
const bgMusic = document.createElement("audio");
bgMusic.id = "bgMusic";
bgMusic.src = CONFIG.music;
bgMusic.loop = CONFIG.musicLoop;
bgMusic.preload = "auto";
bgMusic.playsInline = true;
bgMusic.muted = true;
bgMusic.volume = 1;
document.body.appendChild(bgMusic);

const musicToggle = document.getElementById("musicToggle");
let autoplayStarted = false;
let unmuteAttached = false;

function updateToggleIcon() {
  musicToggle.textContent = (bgMusic.paused || bgMusic.muted) ? "🔇" : "🎵";
}

function tryUnmute() {
  bgMusic.muted = false;
  const p = bgMusic.play();
  if (p && p.catch) p.catch(() => {});
  updateToggleIcon();
}

function attachUnmuteListeners() {
  if (unmuteAttached || !CONFIG.musicAutoplay) return;
  unmuteAttached = true;

  const unmuteOnInteraction = () => {
    tryUnmute();
    events.forEach(evt => document.removeEventListener(evt, unmuteOnInteraction));
  };
  const events = ["click", "touchstart", "touchend", "keydown", "scroll", "pointerdown"];
  events.forEach(evt => document.addEventListener(evt, unmuteOnInteraction, { passive: true }));
}

function startAutoplay() {
  if (!CONFIG.musicAutoplay || autoplayStarted) return;
  autoplayStarted = true;

  const playMuted = () => {
    bgMusic.muted = true;
    bgMusic.play().then(() => {
      updateToggleIcon();
      attachUnmuteListeners();
    }).catch(err => {
      console.log("Autoplay muted gagal, menunggu interaksi pengguna:", err);
      updateToggleIcon();
      attachUnmuteListeners();
    });
  };

  bgMusic.muted = false;
  bgMusic.play().then(() => {
    updateToggleIcon();
  }).catch(() => {
    playMuted();
  });
}

musicToggle.addEventListener("click", (e) => {
  e.stopPropagation();
  if (bgMusic.muted) {
    bgMusic.muted = false;
    bgMusic.play().catch(() => {});
  } else if (bgMusic.paused) {
    bgMusic.play().catch(() => {});
  } else {
    bgMusic.pause();
  }
  updateToggleIcon();
});

if (document.readyState === "complete" || document.readyState === "interactive") {
  startAutoplay();
} else {
  document.addEventListener("DOMContentLoaded", startAutoplay);
}
</script>

</body>
</html>
