<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 320" width="100%" height="100%">
  <defs>
    <!-- Gradients -->
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0D1117"/>
      <stop offset="50%" stop-color="#0a0e1a"/>
      <stop offset="100%" stop-color="#120b1f"/>
    </linearGradient>

    <radialGradient id="hollowPurpleGlow" cx="50%" cy="50%" r="50%">
      <stop offset="0%" stop-color="#BC13FE" stop-opacity="0.45"/>
      <stop offset="40%" stop-color="#7B2CBF" stop-opacity="0.2"/>
      <stop offset="70%" stop-color="#00D4FF" stop-opacity="0.1"/>
      <stop offset="100%" stop-color="#0D1117" stop-opacity="0"/>
    </radialGradient>

    <radialGradient id="sixEyesGlow" cx="50%" cy="50%" r="50%">
      <stop offset="0%" stop-color="#FFFFFF" stop-opacity="1"/>
      <stop offset="30%" stop-color="#00F0FF" stop-opacity="0.9"/>
      <stop offset="100%" stop-color="#0051FF" stop-opacity="0"/>
    </radialGradient>

    <linearGradient id="borderGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#00D4FF"/>
      <stop offset="50%" stop-color="#BC13FE"/>
      <stop offset="100%" stop-color="#00D4FF"/>
    </linearGradient>

    <filter id="neonBlue" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="3" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>

    <filter id="neonPurple" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="4" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>

    <!-- Pixel Grid Pattern -->
    <pattern id="grid" width="20" height="20" patternUnits="userSpaceOnUse">
      <path d="M 20 0 L 0 0 0 20" fill="none" stroke="#1f293d" stroke-width="0.6" opacity="0.5"/>
    </pattern>

    <!-- Scanline Pattern -->
    <pattern id="scanlines" width="4" height="4" patternUnits="userSpaceOnUse">
      <rect width="4" height="2" fill="#000000" opacity="0.18"/>
    </pattern>
  </defs>

  <style>
    .mono { font-family: 'Courier New', Courier, monospace; }
    
    /* Blindfold Lift & Six Eyes Reveal Animation (8s loop) */
    .blindfold-reveal {
      animation: liftBlindfold 8s infinite ease-in-out;
      transform-origin: center;
    }
    @keyframes liftBlindfold {
      0%, 22% { transform: translateY(0px); opacity: 1; }
      30%, 72% { transform: translateY(-20px); opacity: 0.15; }
      82%, 100% { transform: translateY(0px); opacity: 1; }
    }

    .six-eyes-group {
      animation: glowEyes 8s infinite ease-in-out;
    }
    @keyframes glowEyes {
      0%, 24% { opacity: 0; }
      32%, 70% { opacity: 1; }
      80%, 100% { opacity: 0; }
    }

    .aura-pulse {
      animation: pulseAura 4s infinite alternate ease-in-out;
      transform-origin: 205px 160px;
    }
    @keyframes pulseAura {
      0% { transform: scale(0.95); opacity: 0.6; }
      100% { transform: scale(1.12); opacity: 1; }
    }

    .float-p1 { animation: floatUp 5s infinite linear; }
    .float-p2 { animation: floatUp 7s infinite linear 1.5s; }
    .float-p3 { animation: floatUp 6s infinite linear 3s; }
    @keyframes floatUp {
      0% { transform: translateY(0px) opacity(0); opacity: 0; }
      20% { opacity: 0.9; }
      80% { opacity: 0.9; }
      100% { transform: translateY(-120px); opacity: 0; }
    }

    .cursor-blink {
      animation: blink 1s step-end infinite;
    }
    @keyframes blink {
      0%, 100% { opacity: 1; }
      50% { opacity: 0; }
    }

    .ring-spin {
      animation: spin 18s linear infinite;
      transform-origin: 205px 165px;
    }
    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    .status-pulse {
      animation: pulseDot 2s infinite;
    }
    @keyframes pulseDot {
      0%, 100% { fill: #00F0FF; opacity: 1; }
      50% { fill: #BC13FE; opacity: 0.5; }
    }
  </style>

  <!-- Main Background -->
  <rect width="1000" height="320" rx="14" fill="url(#bgGrad)"/>
  <rect width="1000" height="320" rx="14" fill="url(#grid)"/>

  <!-- Retro Cyberpunk Horizon Floor (Bottom) -->
  <g opacity="0.25">
    <line x1="0" y1="270" x2="1000" y2="270" stroke="#00D4FF" stroke-width="1"/>
    <line x1="0" y1="285" x2="1000" y2="285" stroke="#BC13FE" stroke-width="1"/>
    <line x1="0" y1="305" x2="1000" y2="305" stroke="#00D4FF" stroke-width="1"/>
    <line x1="150" y1="270" x2="0" y2="320" stroke="#00D4FF" stroke-width="0.8"/>
    <line x1="350" y1="270" x2="250" y2="320" stroke="#00D4FF" stroke-width="0.8"/>
    <line x1="550" y1="270" x2="550" y2="320" stroke="#BC13FE" stroke-width="0.8"/>
    <line x1="750" y1="270" x2="850" y2="320" stroke="#00D4FF" stroke-width="0.8"/>
    <line x1="900" y1="270" x2="1000" y2="320" stroke="#00D4FF" stroke-width="0.8"/>
  </g>

  <!-- Animated Aura behind Gojo -->
  <circle cx="205" cy="165" r="125" fill="url(#hollowPurpleGlow)" class="aura-pulse"/>
  
  <!-- Rotating Domain Expansion Ring -->
  <g class="ring-spin" opacity="0.35">
    <circle cx="205" cy="165" r="102" fill="none" stroke="#00D4FF" stroke-width="1.5" stroke-dasharray="12 8 4 8"/>
    <circle cx="205" cy="165" r="110" fill="none" stroke="#BC13FE" stroke-width="1" stroke-dasharray="6 14"/>
  </g>

  <!-- Floating Blue & Purple Pixel Particles -->
  <g>
    <rect x="90" y="250" width="6" height="6" fill="#00F0FF" class="float-p1" filter="url(#neonBlue)"/>
    <rect x="130" y="270" width="4" height="4" fill="#BC13FE" class="float-p2" filter="url(#neonPurple)"/>
    <rect x="275" y="240" width="6" height="6" fill="#BC13FE" class="float-p3" filter="url(#neonPurple)"/>
    <rect x="310" y="260" width="5" height="5" fill="#00F0FF" class="float-p1" filter="url(#neonBlue)"/>
    <rect x="160" y="290" width="4" height="4" fill="#00F0FF" class="float-p2"/>
    <rect x="250" y="285" width="5" height="5" fill="#BC13FE" class="float-p1"/>
    <rect x="880" y="260" width="5" height="5" fill="#BC13FE" class="float-p2"/>
    <rect x="930" y="240" width="4" height="4" fill="#00F0FF" class="float-p3"/>
    <rect x="960" y="280" width="6" height="6" fill="#00F0FF" class="float-p1"/>
  </g>

  <!-- PIXEL-ART GOJO SATORU (Center at x=205) -->
  <g transform="translate(125, 75)" shape-rendering="crispEdges">
    <!-- Uniform Shoulders & High Collar -->
    <rect x="20" y="140" width="120" height="55" fill="#161b26"/>
    <rect x="30" y="140" width="100" height="55" fill="#1b2232"/>
    <!-- High Collar -->
    <rect x="44" y="116" width="72" height="32" fill="#131823"/>
    <rect x="52" y="116" width="56" height="24" fill="#1b2232"/>
    <!-- Button -->
    <rect x="76" y="148" width="8" height="8" fill="#00D4FF"/>

    <!-- Neck -->
    <rect x="64" y="108" width="32" height="16" fill="#e8c8b0"/>

    <!-- Face Base -->
    <rect x="48" y="48" width="64" height="64" fill="#f5d9c3"/>
    <!-- Chin taper -->
    <rect x="56" y="112" width="48" height="8" fill="#f5d9c3"/>
    <!-- Subtle cheek shadow -->
    <rect x="48" y="88" width="8" height="24" fill="#e2bfa5"/>
    <rect x="104" y="88" width="8" height="24" fill="#e2bfa5"/>
    <!-- Confident Smirk -->
    <rect x="70" y="98" width="20" height="4" fill="#c9937e"/>
    <rect x="86" y="94" width="6" height="4" fill="#c9937e"/>

    <!-- Ears -->
    <rect x="40" y="72" width="8" height="20" fill="#f5d9c3"/>
    <rect x="112" y="72" width="8" height="20" fill="#f5d9c3"/>

    <!-- White Spiky Hair (Back & Top) -->
    <rect x="36" y="12" width="88" height="36" fill="#eef4ff"/>
    <rect x="28" y="24" width="104" height="32" fill="#dce6f7"/>
    <!-- Hair Spikes -->
    <rect x="24" y="4" width="20" height="20" fill="#f4f8ff"/>
    <rect x="48" y="-8" width="24" height="24" fill="#ffffff"/>
    <rect x="76" y="-12" width="24" height="28" fill="#f4f8ff"/>
    <rect x="104" y="-4" width="24" height="24" fill="#ffffff"/>
    <rect x="120" y="16" width="20" height="24" fill="#dce6f7"/>
    <rect x="16" y="28" width="20" height="20" fill="#dce6f7"/>
    <!-- Side Bangs -->
    <rect x="36" y="48" width="16" height="28" fill="#e4ecfa"/>
    <rect x="108" y="48" width="16" height="28" fill="#e4ecfa"/>
    <!-- Hair Shadow Detail -->
    <rect x="48" y="36" width="64" height="8" fill="#c6d4ed"/>

    <!-- Glowing Six Eyes (Revealed when blindfold lifts) -->
    <g class="six-eyes-group">
      <!-- Aura behind eyes -->
      <ellipse cx="64" cy="74" rx="18" ry="12" fill="url(#sixEyesGlow)"/>
      <ellipse cx="96" cy="74" rx="18" ry="12" fill="url(#sixEyesGlow)"/>
      <!-- Left Eye -->
      <rect x="52" y="68" width="22" height="10" fill="#00D4FF" filter="url(#neonBlue)"/>
      <rect x="56" y="70" width="14" height="6" fill="#FFFFFF"/>
      <rect x="60" y="71" width="6" height="4" fill="#0051FF"/>
      <!-- Right Eye -->
      <rect x="86" y="68" width="22" height="10" fill="#00D4FF" filter="url(#neonBlue)"/>
      <rect x="90" y="70" width="14" height="6" fill="#FFFFFF"/>
      <rect x="94" y="71" width="6" height="4" fill="#0051FF"/>
      <!-- White eyelashes -->
      <rect x="50" y="66" width="24" height="3" fill="#FFFFFF"/>
      <rect x="86" y="66" width="24" height="3" fill="#FFFFFF"/>
    </g>

    <!-- Blindfold (Animated) -->
    <g class="blindfold-reveal">
      <rect x="40" y="54" width="80" height="32" fill="#0a0c10"/>
      <rect x="40" y="54" width="80" height="4" fill="#1f2533"/>
      <rect x="40" y="82" width="80" height="4" fill="#161b26"/>
      <!-- Subtle reflection on blindfold -->
      <rect x="50" y="62" width="18" height="4" fill="#2b3347" opacity="0.6"/>
      <rect x="92" y="62" width="16" height="4" fill="#2b3347" opacity="0.6"/>
    </g>
  </g>

  <!-- RIGHT SIDE: RETRO TERMINAL WINDOW -->
  <g transform="translate(385, 36)">
    <!-- Terminal Box -->
    <rect width="575" height="248" rx="10" fill="#0D1117" fill-opacity="0.88" stroke="#30363d" stroke-width="1.5"/>
    <!-- Terminal Top Bar -->
    <path d="M 0 10 Q 0 0 10 0 L 565 0 Q 575 0 575 10 L 575 32 L 0 32 Z" fill="#161B22"/>
    <circle cx="20" cy="16" r="5" fill="#FF5F56"/>
    <circle cx="38" cy="16" r="5" fill="#FFBD2E"/>
    <circle cx="56" cy="16" r="5" fill="#27C93F"/>
    <text x="287" y="20" fill="#8B949E" font-size="11" text-anchor="middle" class="mono">xsanz02@infinity-domain: ~/profile</text>

    <!-- Status Indicator -->
    <circle cx="535" cy="16" r="4" class="status-pulse"/>
    <text x="546" y="20" fill="#00D4FF" font-size="10" class="mono">ON</text>

    <!-- Terminal Content -->
    <g transform="translate(24, 62)" class="mono">
      <text x="0" y="0" fill="#8B949E" font-size="13">$ ./init_domain.sh --user=XsanZ02</text>
      
      <text x="0" y="34" fill="#FFFFFF" font-size="25" font-weight="bold" letter-spacing="1">
        RAHMAT SURYA <tspan fill="#00D4FF" filter="url(#neonBlue)">PUTRA DILAGA</tspan>
      </text>

      <text x="0" y="60" fill="#BC13FE" font-size="14" font-weight="bold" filter="url(#neonPurple)">
        &gt; Full Stack Developer  |  AI &amp; ML Enthusiast
      </text>

      <line x1="0" y1="76" x2="525" y2="76" stroke="#21262d" stroke-width="1"/>

      <!-- Developer Specs -->
      <text x="0" y="102" fill="#8B949E" font-size="13">alias      : <tspan fill="#E6EDF3">"Agas"</tspan></text>
      <text x="0" y="124" fill="#8B949E" font-size="13">location   : <tspan fill="#E6EDF3">"Indonesia"</tspan></text>
      <text x="0" y="146" fill="#8B949E" font-size="13">education  : <tspan fill="#E6EDF3">"Informatics, INSTIKI"</tspan></text>
      <text x="0" y="168" fill="#8B949E" font-size="13">technique  : <tspan fill="#00F0FF">Six Eyes</tspan> &amp; <tspan fill="#BC13FE">Hollow Purple</tspan><tspan class="cursor-blink" fill="#00F0FF"> _</tspan></text>
    </g>
  </g>

  <!-- Scanlines Overlay -->
  <rect width="1000" height="320" rx="14" fill="url(#scanlines)" pointer-events="none"/>

  <!-- Outer Glowing Border -->
  <rect x="1.5" y="1.5" width="997" height="317" rx="13" fill="none" stroke="url(#borderGrad)" stroke-width="2" opacity="0.85"/>
</svg>
