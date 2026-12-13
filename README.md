Voici le code complet et prêt à copier-coller de **`index.html`** (incluant la capture tactile optimisée pour petits écrans et la création de compte sans conflit de synchronisation) :

```html
<!doctype html>
<html lang="ht" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#090414" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>Bubble Blast Gourdes</title>

  <!-- ===================================================================== -->
  <!-- 🔧 CONFIGURATION FIREBASE : REMPLACEZ LES VALEURS CI-DESSOUS         -->
  <!-- ===================================================================== -->
  <script>
    window.firebaseConfig = {
      apiKey: "REMPLACER_PAR_VOTRE_API_KEY",
      authDomain: "REMPLACER_PAR_VOTRE_PROJET.firebaseapp.com",
      projectId: "REMPLACER_PAR_VOTRE_PROJET_ID",
      storageBucket: "REMPLACER_PAR_VOTRE_PROJET.firebasestorage.app",
      messagingSenderId: "REMPLACER_PAR_VOTRE_SENDER_ID",
      appId: "REMPLACER_PAR_VOTRE_APP_ID"
    };
  </script>

  <!-- Icône PWA intégrée -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 128 128'%3E%3Crect width='128' height='128' rx='28' fill='%23090414'/%3E%3Ccircle cx='44' cy='46' r='22' fill='%23ec4899'/%3E%3Ccircle cx='84' cy='46' r='22' fill='%2322d3ee'/%3E%3Ccircle cx='64' cy='82' r='24' fill='%23facc15'/%3E%3C/svg%3E" />

  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            bg: { deep: '#090414', card: '#140b29', elevated: '#1f123d' }
          }
        }
      }
    };
  </script>

  <!-- React 18 + Babel Standalone via CDN -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <style>
    html, body {
      background-color: #090414;
      color: #ffffff;
      -webkit-tap-highlight-color: transparent;
      overscroll-behavior-y: contain;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }
    .neon-card {
      background: linear-gradient(145deg, rgba(28, 16, 56, 0.94), rgba(14, 7, 30, 0.97));
      border: 1px solid rgba(168, 85, 247, 0.28);
      box-shadow: 0 8px 28px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.06);
    }
    .neon-btn {
      background: linear-gradient(135deg, #9333ea, #ec4899);
      box-shadow: 0 4px 18px rgba(236, 72, 153, 0.4);
      transition: transform 0.12s ease, opacity 0.12s ease;
    }
    .neon-btn:active { transform: scale(0.96); }
    .neon-btn:disabled { opacity: 0.45; box-shadow: none; }
    .gold-btn {
      background: linear-gradient(135deg, #eab308, #f97316);
      box-shadow: 0 4px 16px rgba(250, 204, 21, 0.35);
    }
    .gold-btn:active { transform: scale(0.96); }
    .gold-btn:disabled { opacity: 0.45; box-shadow: none; }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="bg-[#090414] text-white antialiased overflow-x-hidden">
  <div id="root"></div>

  <!-- Firebase SDK via CDN (ESM) -->
  <script type="module">
    import { initializeApp } from 'https://www.gstatic.com/firebasejs/11.0.2/firebase-app.js';
    import {
      getAuth,
      GoogleAuthProvider,
      onAuthStateChanged,
      signInWithEmailAndPassword,
      createUserWithEmailAndPassword,
      signInWithPopup,
      signInWithRedirect,
      getRedirectResult,
      signOut
    } from 'https://www.gstatic.com/firebasejs/11.0.2/firebase-auth.js';
    import {
      getFirestore,
      doc,
      getDoc,
      setDoc,
      updateDoc,
      addDoc,
      collection,
      query,
      where,
      orderBy,
      limit,
      getDocs,
      onSnapshot,
      serverTimestamp,
      increment
    } from 'https://www.gstatic.com/firebasejs/11.0.2/firebase-firestore.js';

    const cfg = window.firebaseConfig || {};
    const configured = Boolean(
      cfg.apiKey &&
      !String(cfg.apiKey).startsWith('REMPLACER') &&
      cfg.projectId &&
      !String(cfg.projectId).startsWith('REMPLACER') &&
      cfg.appId &&
      !String(cfg.appId).startsWith('REMPLACER')
    );

    let app = null, auth = null, db = null, googleProvider = null;
    if (configured) {
      try {
        app = initializeApp(cfg);
        auth = getAuth(app);
        db = getFirestore(app);
        googleProvider = new GoogleAuthProvider();
        googleProvider.setCustomParameters({ prompt: 'select_account' });
      } catch (e) {
        console.error('Firebase init error:', e);
      }
    }

    window.FB = {
      configured: Boolean(configured && auth && db),
      auth,
      db,
      googleProvider,
      onAuthStateChanged,
      signInWithEmailAndPassword,
      createUserWithEmailAndPassword,
      signInWithPopup,
      signInWithRedirect,
      getRedirectResult,
      signOut,
      doc,
      getDoc,
      setDoc,
      updateDoc,
      addDoc,
      collection,
      query,
      where,
      orderBy,
      limit,
      getDocs,
      onSnapshot,
      serverTimestamp,
      increment
    };
    window.dispatchEvent(new Event('fb-ready'));
  </script>

  <!-- Manifest PWA dynamique pour installation écran d'accueil -->
  <script>
    (function () {
      try {
        const manifest = {
          name: 'Bubble Blast Gourdes',
          short_name: 'BubbleGourdes',
          start_url: '.',
          display: 'standalone',
          orientation: 'portrait',
          background_color: '#090414',
          theme_color: '#9333ea',
          icons: [{
            src: "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='112' fill='%23090414'/%3E%3Ccircle cx='170' cy='180' r='82' fill='%23ec4899'/%3E%3Ccircle cx='342' cy='180' r='82' fill='%2322d3ee'/%3E%3Ccircle cx='256' cy='322' r='88' fill='%23facc15'/%3E%3C/svg%3E",
            sizes: '512x512',
            type: 'image/svg+xml',
            purpose: 'any maskable'
          }]
        };
        const blob = new Blob([JSON.stringify(manifest)], { type: 'application/json' });
        const link = document.createElement('link');
        link.rel = 'manifest';
        link.href = URL.createObjectURL(blob);
        document.head.appendChild(link);
      } catch (e) {}
    })();
  </script>

  <!-- APPLICATION REACT COMPLÈTE -->
  <script type="text/babel">
    const { useState, useEffect, useRef, useCallback, useContext, createContext } = React;

    const ADMIN_EMAIL = 'pierreancyto5@gmail.com';
    const LIFE_REGEN_MS = 20 * 60 * 1000;
    const MAX_LIVES = 5;

    // ==================== ICÔNES SVG LÉGÈRES ====================
    const Svg = ({ d, className = 'w-5 h-5', fill = 'none' }) => (
      <svg viewBox="0 0 24 24" fill={fill} stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
        {d}
      </svg>
    );
    const Icons = {
      Gamepad: (p) => <Svg {...p} d={<><line x1="6" y1="12" x2="10" y2="12"/><line x1="8" y1="10" x2="8" y2="14"/><line x1="15" y1="13" x2="15.01" y2="13"/><line x1="18" y1="11" x2="18.01" y2="11"/><rect x="2" y="6" width="20" height="12" rx="6"/></>} />,
      Target: (p) => <Svg {...p} d={<><circle cx="12" cy="12" r="10"/><circle cx="12" cy="12" r="6"/><circle cx="12" cy="12" r="2"/></>} />,
      Bag: (p) => <Svg {...p} d={<><path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></>} />,
      Wallet: (p) => <Svg {...p} d={<><path d="M21 12V7H5a2 2 0 0 1 0-4h14v4"/><path d="M3 5v14a2 2 0 0 0 2 2h16v-5"/><path d="M18 12a2 2 0 0 0 0 4h4v-4Z"/></>} />,
      User: (p) => <Svg {...p} d={<><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></>} />,
      Heart: (p) => <Svg {...p} fill={p.filled ? 'currentColor' : 'none'} d={<path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"/>} />,
      Gift: (p) => <Svg {...p} d={<><polyline points="20 12 20 22 4 22 4 12"/><rect x="2" y="7" width="20" height="5"/><line x1="12" y1="22" x2="12" y2="7"/><path d="M12 7H7.5a2.5 2.5 0 0 1 0-5C11 2 12 7 12 7z"/><path d="M12 7h4.5a2.5 2.5 0 0 0 0-5C13 2 12 7 12 7z"/></>} />,
      Sparkles: (p) => <Svg {...p} d={<><path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275L12 3Z"/></>} />,
      VolumeOn: (p) => <Svg {...p} d={<><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><path d="M15.54 8.46a5 5 0 0 1 0 7.07"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14"/></>} />,
      VolumeOff: (p) => <Svg {...p} d={<><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><line x1="23" y1="9" x2="17" y2="15"/><line x1="17" y1="9" x2="23" y2="15"/></>} />,
      Tv: (p) => <Svg {...p} d={<><rect x="2" y="7" width="20" height="15" rx="2" ry="2"/><polyline points="17 2 12 7 7 2"/></>} />,
      Star: (p) => <Svg {...p} fill={p.filled ? 'currentColor' : 'none'} d={<polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>} />,
      Shield: (p) => <Svg {...p} d={<path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>} />,
      Refresh: (p) => <Svg {...p} d={<><polyline points="23 4 23 10 17 10"/><path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"/></>} />,
      Globe: (p) => <Svg {...p} d={<><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></>} />,
      X: (p) => <Svg {...p} d={<><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></>} />,
      Check: (p) => <Svg {...p} d={<polyline points="20 6 9 17 4 12"/>} />,
      Alert: (p) => <Svg {...p} d={<><path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/></>} />,
      Copy: (p) => <Svg {...p} d={<><rect x="9" y="9" width="13" height="13" rx="2" ry="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></>} />,
      Download: (p) => <Svg {...p} d={<><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></>} />,
      Back: (p) => <Svg {...p} d={<><line x1="19" y1="12" x2="5" y2="12"/><polyline points="12 19 5 12 12 5"/></>} />
    };

    // ==================== TRADUCTIONS HT / FR ====================
    const translations = {
      ht: {
        appName: 'Bubble Blast Gourdes',
        tagline: 'Pete boul, ranmase pwen, touche Goud sou MonCash!',
        nav: { play: 'Jwe', missions: 'Misyon', shop: 'Boutik', wallet: 'Pòtfèy', profile: 'Pwofil' },
        auth: {
          login: 'Konekte',
          register: 'Kreye Kont',
          googleBtn: 'Kontinye ak Google',
          demoBtn: 'Eseye nan Mòd Demo',
          email: 'Imèl',
          password: 'Modpas',
          pseudo: 'Non Jwè (Pseudo)',
          referralOpt: 'Kòd Parennaj (Opsyonèl)',
          haveAccount: 'Ou gen kont deja?',
          noAccount: 'Ou pa gen kont ankò?',
          deviceWarning: 'Sekirite: 1 sèl kont otorize pa telefòn.',
          suspended: 'Kont sa a sispann pa administrasyon an.',
          errorEmpty: 'Tanpri ranpli tout chan obligatwa yo.'
        },
        play: {
          level: 'Nivo',
          shots: 'Boul rete',
          score: 'Pwen',
          nextLife: 'Pwochen lavi nan',
          watchAdLife: 'Gade yon Pib (+1 Lavi)',
          noLives: 'Ou pa gen lavi ankò!',
          noLivesDesc: 'Tann 20 minit, gade yon piblisite oswa achte lavi nan Boutik la.',
          swap: 'Chanje',
          bomb: 'Bonm',
          rainbow: 'Akansyèl',
          laser: 'Lazè',
          winTitle: 'Bravo! Nivo Reyisi!',
          loseTitle: 'Ou Pèdi Nivo a',
          pointsEarned: 'Pwen ou genyen',
          doublePointsAd: 'Double Pwen yo (Gade Pib)',
          doubled: 'Pwen yo double!',
          nextLevel: 'Pwochen Nivo',
          retry: 'Reeseye',
          dailyCapHit: 'Ou rive nan limit pwen pou jodi a.',
          dailyChest: 'Kòf Jounen an',
          luckyWheel: 'Wou Chans',
          tapToAim: 'Lonje dwèt ou pou vize, lage pou tire!'
        },
        missions: {
          title: 'Misyon & Rekonpans',
          resetInfo: 'Misyon yo renouvle a minwi (lè Ayiti)',
          dailyChestTitle: 'Kòf Sekrè (Seri 7 jou)',
          streak: 'Seri jou',
          openChest: 'Louvri Kòf la',
          claimedToday: 'Ou pran l deja jodi a',
          wheelTitle: 'Wou Chans la',
          freeSpin: '1 Tou Gratis / Jou',
          spinNow: 'Vire Wou a',
          adSpin: 'Gade Pib (+1 Tou)',
          dailyMissions: 'Misyon Jodi a',
          claim: 'Pran Rekonpans',
          claimed: 'Reklame',
          inProgress: 'Ankou',
          m1Title: 'Jwe 3 nivo',
          m2Title: 'Pete 100 boul',
          m3Title: 'Gade 3 piblisite',
          referralTitle: 'Envite Zanmi (Parennaj)',
          referralDesc: 'Pataje kòd ou a. Lè zanmi w lan rive nan Nivo 5, ou resevwa bonis!',
          yourCode: 'Kòd pa w',
          copy: 'Kopye',
          copied: 'Kopye!',
          claimReferral: 'Pran Bonis Parennaj'
        },
        shop: {
          title: 'Boutik Dijital',
          subtitle: 'Peye ak pwen ou yo oubyen dirèkteman ak MonCash',
          outOfStock: 'Stòk fini',
          inStock: 'Disponib',
          moncashTitle: 'Peman MonCash Dirèk',
          moncashStep1: '1. Voye montan an sou nimewo MonCash jwèt la:',
          moncashStep2: '2. Mete nimewo MonCash pa w ak ID tranzaksyon an:',
          yourPhone: 'Nimewo MonCash ou (8 chif)',
          txId: 'ID Tranzaksyon MonCash',
          submitOrder: 'Voye Kòmand lan',
          orderSent: 'Kòmand anrejistre! Admin ap verifye li pou livre atik la otomatikman.',
          boughtSuccess: 'Atik achte ak livre nan kont ou!',
          notEnoughPts: 'Ou pa gen ase pwen.',
          myOrders: 'Kòmand mwen yo',
          items: {
            lives_5: 'Pakè 5 Lavi',
            bomb_3: '3 Bonm Eksplozif',
            rainbow_3: '3 Boul Akansyèl',
            laser_3: '3 Vize Lazè',
            vip_7d: 'Bonis VIP (Pwen x2 pou 7 jou)',
            noads_30d: 'San Piblisite (30 jou)',
            wheel_3: '3 Tou Wou Chans'
          }
        },
        wallet: {
          title: 'Pòtfèy Mwen',
          pointsBal: 'Balans Pwen',
          htgBal: 'Balans Goud (HTG)',
          dailyProgress: 'Pwen jodi a',
          convertTitle: 'Konvèti Pwen an Goud',
          willReceive: 'Ou ap resevwa',
          convertBtn: 'Konvèti kounye a',
          withdrawTitle: 'Retrè sou MonCash',
          moncashPhone: 'Nimewo MonCash (8 chif)',
          amountHtg: 'Montan HTG pou retire',
          withdrawBtn: 'Mande Retrè',
          ruleAge: 'Kont lan dwe gen omwen 3 jou ansyènte pou w retire.',
          ruleDaily: 'Ou ka fè 1 sèl retrè pa jou.',
          history: 'Istorik Tranzaksyon & Retrè',
          status: { pending: 'An atant', paid: 'Peye', rejected: 'Refize', delivered: 'Livre' },
          reason: 'Rezon'
        },
        profile: {
          memberSince: 'Manm depi',
          stats: 'Estatistik',
          totalPopped: 'Boul pete',
          gamesPlayed: 'Pati jwe',
          inventory: 'Envantè Bonis',
          logout: 'Dekonekte',
          language: 'Lang / Langue',
          adminPortal: 'Aksè Tablo Admin',
          noAdsActive: 'San Pib Aktif',
          vipActive: 'VIP x2 Aktif'
        },
        ads: {
          watching: 'Ap gade piblisite...',
          wait: 'Tanpri tann',
          rewardReady: 'Rekonpans prè!',
          claimReward: 'Pran Rekonpans lan',
          slotLabel: 'Espas Piblisite Ofisyèl',
          unconfiguredNote: 'Mòd apèsi: Piblisite reyèl ap parèt lè Admin mete ID AdSense/AdMob nan Paramèt.',
          noAdsVip: 'Ou gen pas San Pib! Rekonpans akòde dirèkteman.'
        },
        admin: {
          title: 'Tablo Administrasyon',
          overview: 'Apèsi',
          users: 'Itilizatè',
          withdrawals: 'Retrè',
          orders: 'Kòmand',
          settings: 'Paramèt',
          logs: 'Jounal',
          profitAlert: 'ALÈT RANTABILITE: Goud distribye depase limit konfigire a! Plafon pwen chak jou a desann otomatikman.',
          maintenanceTitle: 'Jis yon ti poz!',
          maintenanceMsg: 'Aplikasyon an anba antretyen. Tounen nan yon ti moman.'
        }
      },
      fr: {
        appName: 'Bubble Blast Gourdes',
        tagline: 'Éclatez des bulles, gagnez des points, retirez en Gourdes via MonCash !',
        nav: { play: 'Jouer', missions: 'Missions', shop: 'Boutique', wallet: 'Portefeuille', profile: 'Profil' },
        auth: {
          login: 'Connexion',
          register: 'Inscription',
          googleBtn: 'Continuer avec Google',
          demoBtn: 'Tester en Mode Démo',
          email: 'Email',
          password: 'Mot de passe',
          pseudo: 'Pseudo',
          referralOpt: 'Code de parrainage (Optionnel)',
          haveAccount: 'Déjà un compte ?',
          noAccount: 'Pas encore de compte ?',
          deviceWarning: 'Sécurité : 1 seul compte autorisé par appareil.',
          suspended: 'Ce compte a été suspendu par l’administration.',
          errorEmpty: 'Veuillez remplir tous les champs obligatoires.'
        },
        play: {
          level: 'Niveau',
          shots: 'Tirs',
          score: 'Score',
          nextLife: 'Prochaine vie dans',
          watchAdLife: 'Regarder une pub (+1 Vie)',
          noLives: 'Plus de vies !',
          noLivesDesc: 'Patientez 20 min, regardez une pub ou achetez des vies dans la Boutique.',
          swap: 'Échanger',
          bomb: 'Bombe',
          rainbow: 'Arc-en-ciel',
          laser: 'Laser',
          winTitle: 'Bravo ! Niveau Réussi !',
          loseTitle: 'Niveau Échoué',
          pointsEarned: 'Points gagnés',
          doublePointsAd: 'Doubler les points (Pub)',
          doubled: 'Points doublés !',
          nextLevel: 'Niveau Suivant',
          retry: 'Réessayer',
          dailyCapHit: 'Plafond quotidien de points atteint.',
          dailyChest: 'Coffre du jour',
          luckyWheel: 'Roue chance',
          tapToAim: 'Glissez pour viser, relâchez pour tirer !'
        },
        missions: {
          title: 'Missions & Récompenses',
          resetInfo: 'Renouvelées à minuit (heure d’Haïti)',
          dailyChestTitle: 'Coffre Quotidien (Série 7j)',
          streak: 'Série',
          openChest: 'Ouvrir le Coffre',
          claimedToday: 'Déjà réclamé aujourd’hui',
          wheelTitle: 'Roue de la Chance',
          freeSpin: '1 Tour Gratuit / Jour',
          spinNow: 'Tourner la Roue',
          adSpin: 'Regarder une Pub (+1 Tour)',
          dailyMissions: 'Missions du Jour',
          claim: 'Réclamer',
          claimed: 'Réclamé',
          inProgress: 'En cours',
          m1Title: 'Jouer 3 niveaux',
          m2Title: 'Éclater 100 bulles',
          m3Title: 'Regarder 3 pubs',
          referralTitle: 'Parrainage',
          referralDesc: 'Partagez votre code. Recevez un bonus quand votre filleul atteint le Niveau 5 !',
          yourCode: 'Votre code',
          copy: 'Copier',
          copied: 'Copié !',
          claimReferral: 'Réclamer Bonus Parrainage'
        },
        shop: {
          title: 'Boutique Numérique',
          subtitle: 'Payez avec vos points ou via MonCash',
          outOfStock: 'Rupture de stock',
          inStock: 'En stock',
          moncashTitle: 'Paiement MonCash Direct',
          moncashStep1: '1. Envoyez le montant au numéro MonCash du jeu :',
          moncashStep2: '2. Saisissez votre numéro MonCash et l’ID de transaction :',
          yourPhone: 'Votre numéro MonCash (8 chiffres)',
          txId: 'ID de Transaction MonCash',
          submitOrder: 'Valider la commande',
          orderSent: 'Commande envoyée ! L’admin vérifiera pour livraison automatique.',
          boughtSuccess: 'Article acheté et livré !',
          notEnoughPts: 'Points insuffisants.',
          myOrders: 'Mes Commandes',
          items: {
            lives_5: 'Pack 5 Vies',
            bomb_3: '3 Bombes Explosives',
            rainbow_3: '3 Bulles Arc-en-ciel',
            laser_3: '3 Visées Laser',
            vip_7d: 'Bonus VIP (Points x2 / 7j)',
            noads_30d: 'Suppression Pubs (30j)',
            wheel_3: '3 Tours de Roue'
          }
        },
        wallet: {
          title: 'Mon Portefeuille',
          pointsBal: 'Solde Points',
          htgBal: 'Solde Gourdes (HTG)',
          dailyProgress: 'Points du jour',
          convertTitle: 'Convertir Points en Gourdes',
          willReceive: 'Vous recevrez',
          convertBtn: 'Convertir maintenant',
          withdrawTitle: 'Retrait MonCash',
          moncashPhone: 'Numéro MonCash (8 chiffres)',
          amountHtg: 'Montant HTG à retirer',
          withdrawBtn: 'Demander le retrait',
          ruleAge: 'Compte requis : 3 jours d’ancienneté minimum.',
          ruleDaily: 'Maximum 1 retrait par jour.',
          history: 'Historique Transactions & Retraits',
          status: { pending: 'En attente', paid: 'Payé', rejected: 'Refusé', delivered: 'Livré' },
          reason: 'Motif'
        },
        profile: {
          memberSince: 'Membre depuis',
          stats: 'Statistiques',
          totalPopped: 'Bulles éclatées',
          gamesPlayed: 'Parties jouées',
          inventory: 'Inventaire Bonus',
          logout: 'Déconnexion',
          language: 'Langue / Lang',
          adminPortal: 'Tableau de bord Admin',
          noAdsActive: 'Sans Pub Actif',
          vipActive: 'VIP x2 Actif'
        },
        ads: {
          watching: 'Publicité en cours...',
          wait: 'Veuillez patienter',
          rewardReady: 'Récompense prête !',
          claimReward: 'Récupérer la récompense',
          slotLabel: 'Emplacement Publicitaire Officiel',
          unconfiguredNote: 'Mode aperçu : Les vraies pubs s’afficheront quand l’Admin renseignera son ID éditeur.',
          noAdsVip: 'Pass Sans Pub actif ! Récompense accordée instantanément.'
        },
        admin: {
          title: 'Dashboard Administrateur',
          overview: 'Vue globale',
          users: 'Utilisateurs',
          withdrawals: 'Retraits',
          orders: 'Boutique',
          settings: 'Paramètres',
          logs: 'Journal',
          profitAlert: 'ALERTE RENTABILITÉ : Les Gourdes distribuées dépassent le seuil configuré ! Plafond quotidien réduit automatiquement.',
          maintenanceTitle: 'Maintenance en cours',
          maintenanceMsg: 'L’application est temporairement en maintenance. Revenez dans quelques minutes.'
        }
      }
    };

    // ==================== MOTEUR AUDIO WEB AUDIO API ====================
    const sound = {
      ctx: null,
      muted: localStorage.getItem('bb_muted') === '1',
      ensure() {
        if (this.muted) return null;
        if (!this.ctx) {
          const AC = window.AudioContext || window.webkitAudioContext;
          if (AC) this.ctx = new AC();
        }
        if (this.ctx && this.ctx.state === 'suspended') this.ctx.resume().catch(() => {});
        return this.ctx;
      },
      setMuted(v) {
        this.muted = v;
        localStorage.setItem('bb_muted', v ? '1' : '0');
      },
      vibrate(p = 14) {
        if (!this.muted && navigator.vibrate) {
          try { navigator.vibrate(p); } catch {}
        }
      },
      tone(freq, dur = 0.08, type = 'sine', gainVal = 0.14, freqEnd = null) {
        const ctx = this.ensure();
        if (!ctx) return;
        const now = ctx.currentTime;
        const o = ctx.createOscillator();
        const g = ctx.createGain();
        o.type = type;
        o.frequency.setValueAtTime(freq, now);
        if (freqEnd) o.frequency.exponentialRampToValueAtTime(Math.max(40, freqEnd), now + dur);
        g.gain.setValueAtTime(gainVal, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + dur);
        o.connect(g);
        g.connect(ctx.destination);
        o.start(now);
        o.stop(now + dur);
      },
      shoot() { this.tone(260, 0.09, 'triangle', 0.14, 540); this.vibrate(10); },
      bounce() { this.tone(420, 0.05, 'sine', 0.08, 300); },
      pop(c = 1) { const b = 360 + Math.min(c, 8) * 55; this.tone(b, 0.09, 'sine', 0.16, b * 1.45); this.vibrate(14); },
      bomb() { this.tone(140, 0.28, 'sawtooth', 0.22, 42); this.vibrate([30, 20, 40]); },
      tap() { this.tone(600, 0.04, 'sine', 0.08); },
      win() { [523, 659, 784, 1046].forEach((f, i) => setTimeout(() => this.tone(f, 0.18, 'triangle', 0.16), i * 95)); this.vibrate([25, 30, 50]); },
      lose() { [360, 300, 220].forEach((f, i) => setTimeout(() => this.tone(f, 0.2, 'sawtooth', 0.12), i * 120)); this.vibrate([40, 30, 40]); }
    };

    // ==================== UTILITAIRES TEMPS & APPAREIL ====================
    function getHaitiDateKey(date = new Date()) {
      return new Intl.DateTimeFormat('en-CA', {
        timeZone: 'America/Port-au-Prince',
        year: 'numeric',
        month: '2-digit',
        day: '2-digit'
      }).format(date);
    }
    function getYesterdayHaitiKey() {
      return getHaitiDateKey(new Date(Date.now() - 86400000));
    }
    function getDaysOld(createdAt) {
      if (!createdAt) return 0;
      const ms = typeof createdAt === 'number' ? createdAt : createdAt.toMillis ? createdAt.toMillis() : new Date(createdAt).getTime();
      return Math.floor((Date.now() - ms) / 86400000);
    }
    function formatShortDate(ts) {
      if (!ts) return '-';
      const d = typeof ts === 'number' ? new Date(ts) : ts.toDate ? ts.toDate() : new Date(ts);
      return d.toLocaleDateString('fr-FR', { day: '2-digit', month: '2-digit', year: '2-digit', hour: '2-digit', minute: '2-digit' });
    }
    async function getDeviceFingerprint() {
      const stored = localStorage.getItem('bb_device_id');
      const raw = [
        navigator.userAgent || '',
        navigator.language || '',
        `${screen.width}x${screen.height}x${screen.colorDepth}`,
        Intl.DateTimeFormat().resolvedOptions().timeZone || '',
        navigator.hardwareConcurrency || 0
      ].join('|');
      let hex = '';
      if (window.crypto && window.crypto.subtle) {
        const dig = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(raw));
        hex = Array.from(new Uint8Array(dig)).map(b => b.toString(16).padStart(2, '0')).join('').slice(0, 24);
      } else {
        let h = 5381;
        for (let i = 0; i < raw.length; i++) h = (h * 33) ^ raw.charCodeAt(i);
        hex = Math.abs(h).toString(16).padStart(12, '0');
      }
      if (stored && stored !== hex) return stored;
      localStorage.setItem('bb_device_id', hex);
      return hex;
    }
    function generateReferralCode(pseudo = 'BUB') {
      const clean = (pseudo || 'BUB').replace(/[^a-zA-Z0-9]/g, '').toUpperCase().slice(0, 4) || 'BUB';
      return `${clean}-${Math.random().toString(36).substring(2, 6).toUpperCase()}`;
    }

    const DEFAULT_APP_CONFIG = {
      pointsPerHtg: 2000,
      dailyPointsCap: 3000,
      minWithdrawalHtg: 100,
      estRevenuePerAdHtg: 0.45,
      maxPayoutPercent: 60,
      moncashNumber: '49260222',
      adPublisherId: '',
      maintenanceMode: false,
      announcement: 'Byenvini sou Bubble Blast Gourdes! Jwe chak jou pou genyen plis pwen ak Goud.',
      referralBonusPoints: 400,
      referralMaxCount: 25,
      dailyRewards: [50, 80, 120, 170, 230, 320, 500],
      missionRewards: { play3: 150, pop100: 200, watch3: 250 },
      shopItems: [
        { id: 'lives_5', pointsPrice: 250, htgPrice: 15, stock: 999, active: true, qty: 5 },
        { id: 'bomb_3', pointsPrice: 400, htgPrice: 20, stock: 999, active: true, qty: 3 },
        { id: 'rainbow_3', pointsPrice: 450, htgPrice: 25, stock: 999, active: true, qty: 3 },
        { id: 'laser_3', pointsPrice: 350, htgPrice: 18, stock: 999, active: true, qty: 3 },
        { id: 'wheel_3', pointsPrice: 500, htgPrice: 25, stock: 999, active: true, qty: 3 },
        { id: 'vip_7d', pointsPrice: 3500, htgPrice: 150, stock: 200, active: true, qty: 7 },
        { id: 'noads_30d', pointsPrice: 6000, htgPrice: 250, stock: 100, active: true, qty: 30 }
      ]
    };

    function buildDemoAdminDataset() {
      const today = getHaitiDateKey();
      const d = (off) => getHaitiDateKey(new Date(Date.now() - off * 86400000));
      return {
        users: [
          { uid: 'demo_u1', pseudo: 'TiJean_PAP', email: 'tijean@example.ht', points: 2450, htgBalance: 125, level: 14, streak: 5, lives: 5, isSuspended: false, totalPopped: 1840, gamesPlayed: 42, createdAt: Date.now() - 9 * 86400000, lastActiveDate: today, deviceFingerprint: 'a91f30c2e110' },
          { uid: 'demo_u2', pseudo: 'Nadège_Cap', email: 'nadege@example.ht', points: 980, htgBalance: 45, level: 8, streak: 3, lives: 4, isSuspended: false, totalPopped: 790, gamesPlayed: 19, createdAt: Date.now() - 5 * 86400000, lastActiveDate: today, deviceFingerprint: 'b412cc98d002' },
          { uid: 'demo_u3', pseudo: 'Kensley_Cayes', email: 'kensley@example.ht', points: 3100, htgBalance: 210, level: 22, streak: 7, lives: 5, isSuspended: false, totalPopped: 4120, gamesPlayed: 88, createdAt: Date.now() - 18 * 86400000, lastActiveDate: today, deviceFingerprint: 'f9018812aa77' },
          { uid: 'demo_u4', pseudo: 'BotTest99', email: 'spam99@example.ht', points: 4900, htgBalance: 0, level: 3, streak: 1, lives: 5, isSuspended: true, totalPopped: 120, gamesPlayed: 4, createdAt: Date.now() - 86400000, lastActiveDate: d(1), deviceFingerprint: 'a91f30c2e110' }
        ],
        withdrawals: [
          { id: 'w_1', uid: 'demo_u1', pseudo: 'TiJean_PAP', phone: '37451289', amountHtg: 120, status: 'pending', createdAt: Date.now() - 3600000 },
          { id: 'w_2', uid: 'demo_u3', pseudo: 'Kensley_Cayes', phone: '44129800', amountHtg: 150, status: 'paid', createdAt: Date.now() - 172800000 },
          { id: 'w_3', uid: 'demo_u2', pseudo: 'Nadège_Cap', phone: '31002211', amountHtg: 100, status: 'rejected', reason: 'Nimewo MonCash pa anrejistre', createdAt: Date.now() - 259200000 }
        ],
        orders: [
          { id: 'o_1', uid: 'demo_u2', pseudo: 'Nadège_Cap', itemId: 'vip_7d', qty: 7, paymentMethod: 'moncash', amountHtg: 150, phone: '38221144', moncashTxId: 'MC-88421094', status: 'pending', createdAt: Date.now() - 2400000 },
          { id: 'o_2', uid: 'demo_u1', pseudo: 'TiJean_PAP', itemId: 'bomb_3', qty: 3, paymentMethod: 'moncash', amountHtg: 20, phone: '37451289', moncashTxId: 'MC-77410029', status: 'delivered', createdAt: Date.now() - 86400000 }
        ],
        dailyStats: [
          { date: d(6), adViews: 410, pointsDistributed: 64000, htgDistributed: 65, activeUsers: 48, newUsers: 9 },
          { date: d(5), adViews: 520, pointsDistributed: 79000, htgDistributed: 82, activeUsers: 61, newUsers: 14 },
          { date: d(4), adViews: 610, pointsDistributed: 92000, htgDistributed: 95, activeUsers: 73, newUsers: 11 },
          { date: d(3), adViews: 480, pointsDistributed: 85000, htgDistributed: 110, activeUsers: 66, newUsers: 8 },
          { date: d(2), adViews: 730, pointsDistributed: 118000, htgDistributed: 130, activeUsers: 89, newUsers: 19 },
          { date: d(1), adViews: 810, pointsDistributed: 129000, htgDistributed: 145, activeUsers: 95, newUsers: 16 },
          { date: today, adViews: 620, pointsDistributed: 98000, htgDistributed: 120, activeUsers: 84, newUsers: 12 }
        ],
        fraudAlerts: [
          { id: 'f_1', uid: 'demo_u4', pseudo: 'BotTest99', type: 'multi_account_device', details: 'Mem anprent aparèy ak TiJean_PAP (a91f30c2e110)', resolved: false, createdAt: Date.now() - 7200000 },
          { id: 'f_2', uid: 'demo_u4', pseudo: 'BotTest99', type: 'velocity_spike', details: 'Plis pase 6 reklamasyon pwen nan 60 segonn', resolved: false, createdAt: Date.now() - 5400000 }
        ],
        adminLogs: [
          { id: 'l_1', adminEmail: ADMIN_EMAIL, action: 'APPROVE_WITHDRAWAL', details: 'Retrè 150 HTG valide pou Kensley_Cayes', createdAt: Date.now() - 172800000 }
        ]
      };
    }

    // ==================== CONTEXTE GLOBAL ====================
    const AppContext = createContext(null);
    const useApp = () => useContext(AppContext);

    function AppProvider({ children }) {
      const [fb, setFb] = useState(() => window.FB || null);
      const [lang, setLang] = useState(() => localStorage.getItem('bb_lang') || 'ht');
      const [demoMode, setDemoMode] = useState(() => localStorage.getItem('bb_demo') === '1');
      const [authUser, setAuthUser] = useState(null);
      const [userDoc, setUserDoc] = useState(null);
      const [appConfig, setAppConfig] = useState(DEFAULT_APP_CONFIG);
      const [transactions, setTransactions] = useState([]);
      const [withdrawals, setWithdrawals] = useState([]);
      const [orders, setOrders] = useState([]);
      const [pendingReferrals, setPendingReferrals] = useState([]);
      const [todayGlobalStats, setTodayGlobalStats] = useState(null);
      const [loading, setLoading] = useState(true);
      const [toast, setToast] = useState(null);
      const claimTimesRef = useRef([]);

      const t = translations[lang] || translations.ht;

      useEffect(() => {
        if (window.FB) { setFb(window.FB); return; }
        const onReady = () => setFb(window.FB);
        window.addEventListener('fb-ready', onReady);
        return () => window.removeEventListener('fb-ready', onReady);
      }, []);

      const showToast = useCallback((msg, type = 'info') => {
        setToast({ msg, type, id: Date.now() });
        setTimeout(() => setToast(null), 3400);
      }, []);

      const toggleLang = useCallback(() => {
        setLang(prev => {
          const nxt = prev === 'ht' ? 'fr' : 'ht';
          localStorage.setItem('bb_lang', nxt);
          return nxt;
        });
      }, []);

      const getEffectiveDailyCap = useCallback(() => {
        const base = appConfig.dailyPointsCap || 3000;
        if (!todayGlobalStats) return base;
        const rev = (todayGlobalStats.adViews || 0) * (appConfig.estRevenuePerAdHtg || 0.45);
        const out = todayGlobalStats.htgDistributed || 0;
        const maxPct = (appConfig.maxPayoutPercent || 60) / 100;
        if (rev > 0 && out > rev * maxPct) return Math.max(500, Math.floor(base * 0.5));
        return base;
      }, [appConfig, todayGlobalStats]);

      const syncDailyAndLives = useCallback(async (uData, isDemo, fbInst) => {
        if (!uData) return uData;
        const today = getHaitiDateKey();
        const yesterday = getYesterdayHaitiKey();
        const patch = {};
        let changed = false;

        if (uData.lastActiveDate !== today) {
          patch.lastActiveDate = today;
          patch.dailyPointsEarned = 0;
          patch.missions = { date: today, levelsPlayed: 0, bubblesPopped: 0, adsWatched: 0, claimed: { play3: false, pop100: false, watch3: false } };
          patch.wheelFreeDate = '';
          patch.wheelAdSpinsToday = 0;
          if (uData.lastChestDate && uData.lastChestDate !== yesterday && uData.lastChestDate !== today) {
            patch.streak = 0;
          }
          changed = true;
        }

        const now = Date.now();
        if ((uData.lives ?? 5) < MAX_LIVES) {
          const lastRegen = uData.lastLifeRegenAt || now;
          const elapsed = now - lastRegen;
          if (elapsed >= LIFE_REGEN_MS) {
            const gained = Math.floor(elapsed / LIFE_REGEN_MS);
            const newLives = Math.min(MAX_LIVES, (uData.lives ?? 0) + gained);
            patch.lives = newLives;
            patch.lastLifeRegenAt = newLives >= MAX_LIVES ? now : lastRegen + gained * LIFE_REGEN_MS;
            changed = true;
          }
        }

        if (changed) {
          const updated = { ...uData, ...patch };
          if (isDemo || !fbInst?.db) {
            localStorage.setItem('bb_demo_user', JSON.stringify(updated));
            setUserDoc(updated);
          } else {
            await fbInst.updateDoc(fbInst.doc(fbInst.db, 'users', uData.uid), patch).catch(() => {});
          }
          return updated;
        }
        return uData;
      }, []);

      // Chargement Config + Auth (Point unique de création profil sans race condition)
      useEffect(() => {
        if (!fb) return;
        const useDemo = demoMode || !fb.configured;

        if (useDemo) {
          const savedCfg = localStorage.getItem('bb_demo_config');
          if (savedCfg) { try { setAppConfig({ ...DEFAULT_APP_CONFIG, ...JSON.parse(savedCfg) }); } catch {} }
          const savedUser = localStorage.getItem('bb_demo_user');
          if (savedUser) {
            const parsed = JSON.parse(savedUser);
            setAuthUser({ uid: parsed.uid, email: parsed.email });
            syncDailyAndLives(parsed, true, fb).then(setUserDoc);
            setTransactions(JSON.parse(localStorage.getItem('bb_demo_tx') || '[]'));
            setWithdrawals(JSON.parse(localStorage.getItem('bb_demo_wd') || '[]'));
            setOrders(JSON.parse(localStorage.getItem('bb_demo_orders') || '[]'));
          }
          setLoading(false);
          return;
        }

        fb.getRedirectResult(fb.auth).catch(() => {});

        const unsubCfg = fb.onSnapshot(fb.doc(fb.db, 'config', 'app'), (snap) => {
          if (snap.exists()) setAppConfig({ ...DEFAULT_APP_CONFIG, ...snap.data() });
        }, () => {});

        let unsubUser = null;
        let unsubSubs = [];
        const clearSubs = () => {
          if (unsubUser) { unsubUser(); unsubUser = null; }
          unsubSubs.forEach(u => { try { u(); } catch {} });
          unsubSubs = [];
        };

        const unsubAuth = fb.onAuthStateChanged(fb.auth, async (fbUser) => {
          clearSubs();
          setAuthUser(fbUser);
          if (!fbUser) { setUserDoc(null); setLoading(false); return; }

          const userRef = fb.doc(fb.db, 'users', fbUser.uid);
          const snap = await fb.getDoc(userRef);

          if (!snap.exists()) {
            let regMeta = {};
            try {
              regMeta = JSON.parse(localStorage.getItem('bb_reg_meta') || '{}');
              localStorage.removeItem('bb_reg_meta');
            } catch {}

            const fp = await getDeviceFingerprint();
            let devOwner = null;
            try {
              const devSnap = await fb.getDoc(fb.doc(fb.db, 'devices', fp));
              if (devSnap.exists()) devOwner = devSnap.data().uid;
              else await fb.setDoc(fb.doc(fb.db, 'devices', fp), { uid: fbUser.uid, createdAt: fb.serverTimestamp() });
            } catch {}

            const pseudo = (regMeta.pseudo || fbUser.displayName || fbUser.email?.split('@')[0] || 'Jwè').slice(0, 18);
            const myCode = generateReferralCode(pseudo);
            const today = getHaitiDateKey();
            let referrerUid = '';
            if (regMeta.refCode) {
              try {
                const rSnap = await fb.getDoc(fb.doc(fb.db, 'referrals', regMeta.refCode.toUpperCase()));
                if (rSnap.exists()) referrerUid = rSnap.data().uid;
              } catch {}
            }

            await fb.setDoc(userRef, {
              uid: fbUser.uid,
              email: fbUser.email || '',
              pseudo,
              points: 100,
              htgBalance: 0,
              level: 1,
              streak: 0,
              lives: 5,
              lastLifeRegenAt: Date.now(),
              dailyPointsEarned: 0,
              lastActiveDate: today,
              lastChestDate: '',
              wheelFreeDate: '',
              wheelAdSpinsToday: 0,
              wheelExtraSpins: 0,
              missions: { date: today, levelsPlayed: 0, bubblesPopped: 0, adsWatched: 0, claimed: { play3: false, pop100: false, watch3: false } },
              inventory: { bomb: 1, rainbow: 1, laser: 1 },
              vipUntil: 0,
              noAdsUntil: 0,
              referralCode: myCode,
              referredByUid: referrerUid,
              referralClaimedCount: 0,
              deviceFingerprint: fp,
              isSuspended: false,
              totalPopped: 0,
              gamesPlayed: 0,
              lastWithdrawalDate: '',
              createdAt: fb.serverTimestamp()
            });
            await fb.setDoc(fb.doc(fb.db, 'referrals', myCode), { uid: fbUser.uid }).catch(() => {});

            if (devOwner && devOwner !== fbUser.uid) {
              await fb.addDoc(fb.collection(fb.db, 'fraud_alerts'), {
                uid: fbUser.uid, pseudo, type: 'multi_account_device',
                details: `Appareil partagé avec UID ${devOwner} (${fp})`, resolved: false, createdAt: fb.serverTimestamp()
              }).catch(() => {});
            }
          }

          unsubUser = fb.onSnapshot(userRef, async (dSnap) => {
            if (dSnap.exists()) {
              const synced = await syncDailyAndLives({ ...dSnap.data(), uid: fbUser.uid }, false, fb);
              setUserDoc(synced);
            }
            setLoading(false);
          });

          try {
            unsubSubs.push(fb.onSnapshot(fb.query(fb.collection(fb.db, 'transactions'), fb.where('uid', '==', fbUser.uid), fb.orderBy('createdAt', 'desc'), fb.limit(25)), s => setTransactions(s.docs.map(d => ({ id: d.id, ...d.data() })))));
            unsubSubs.push(fb.onSnapshot(fb.query(fb.collection(fb.db, 'withdrawals'), fb.where('uid', '==', fbUser.uid), fb.orderBy('createdAt', 'desc'), fb.limit(15)), s => setWithdrawals(s.docs.map(d => ({ id: d.id, ...d.data() })))));
            unsubSubs.push(fb.onSnapshot(fb.query(fb.collection(fb.db, 'shop_orders'), fb.where('uid', '==', fbUser.uid), fb.orderBy('createdAt', 'desc'), fb.limit(15)), s => setOrders(s.docs.map(d => ({ id: d.id, ...d.data() })))));
            unsubSubs.push(fb.onSnapshot(fb.query(fb.collection(fb.db, 'referral_rewards'), fb.where('referrerUid', '==', fbUser.uid), fb.where('status', '==', 'ready')), s => setPendingReferrals(s.docs.map(d => ({ id: d.id, ...d.data() })))));
          } catch {}
        });

        return () => { unsubCfg(); unsubAuth(); clearSubs(); };
      }, [fb, demoMode, syncDailyAndLives]);

      const patchUser = useCallback(async (patch) => {
        if (!userDoc) return;
        if (demoMode || !fb?.configured) {
          const updated = { ...userDoc, ...patch };
          setUserDoc(updated);
          localStorage.setItem('bb_demo_user', JSON.stringify(updated));
          return;
        }
        await fb.updateDoc(fb.doc(fb.db, 'users', userDoc.uid), patch);
      }, [userDoc, demoMode, fb]);

      const logTransaction = useCallback(async (type, amountLabel, details) => {
        if (!userDoc) return;
        const entry = { uid: userDoc.uid, type, amountLabel, details, createdAt: (demoMode || !fb?.configured) ? Date.now() : fb.serverTimestamp() };
        if (demoMode || !fb?.configured) {
          setTransactions(prev => {
            const nxt = [{ id: 'tx_' + Date.now(), ...entry }, ...prev].slice(0, 30);
            localStorage.setItem('bb_demo_tx', JSON.stringify(nxt));
            return nxt;
          });
          return;
        }
        await fb.addDoc(fb.collection(fb.db, 'transactions'), entry).catch(() => {});
      }, [userDoc, demoMode, fb]);

      const incrementDailyStat = useCallback(async (fields) => {
        if (demoMode || !fb?.configured) return;
        const today = getHaitiDateKey();
        const ref = fb.doc(fb.db, 'stats_daily', today);
        try {
          const snap = await fb.getDoc(ref);
          if (!snap.exists()) {
            await fb.setDoc(ref, { date: today, adViews: fields.adViews || 0, pointsDistributed: fields.pointsDistributed || 0, htgDistributed: fields.htgDistributed || 0, activeUsers: 1, newUsers: fields.newUsers || 0 });
          } else {
            const p = {};
            Object.entries(fields).forEach(([k, v]) => { p[k] = fb.increment(v); });
            await fb.updateDoc(ref, p);
          }
        } catch {}
      }, [demoMode, fb]);

      const awardPoints = useCallback(async (rawPoints, reason = 'gameplay', ignoreVip = false) => {
        if (!userDoc || rawPoints <= 0) return 0;
        const now = Date.now();
        claimTimesRef.current = claimTimesRef.current.filter(ts => now - ts < 60000);
        claimTimesRef.current.push(now);
        if (claimTimesRef.current.length > 6 || rawPoints > 900) {
          if (!demoMode && fb?.configured) {
            await fb.addDoc(fb.collection(fb.db, 'fraud_alerts'), {
              uid: userDoc.uid, pseudo: userDoc.pseudo, type: 'velocity_or_impossible_points',
              details: `+${rawPoints} pts (${reason}) | ${claimTimesRef.current.length} req/min`, resolved: false, createdAt: fb.serverTimestamp()
            }).catch(() => {});
          }
          return 0;
        }

        const isVip = (userDoc.vipUntil || 0) > now;
        const mult = !ignoreVip && isVip ? rawPoints * 2 : rawPoints;
        const cap = getEffectiveDailyCap();
        const earned = userDoc.dailyPointsEarned || 0;
        const granted = Math.min(mult, Math.max(0, cap - earned));
        if (granted <= 0) { showToast(t.play.dailyCapHit, 'warn'); return 0; }

        await patchUser({ points: (userDoc.points || 0) + granted, dailyPointsEarned: earned + granted });
        await logTransaction('points_in', `+${granted} pts`, reason);
        await incrementDailyStat({ pointsDistributed: granted });
        return granted;
      }, [userDoc, demoMode, fb, getEffectiveDailyCap, patchUser, logTransaction, incrementDailyStat, showToast, t.play.dailyCapHit]);

      const loginDemo = useCallback((asAdmin = false) => {
        localStorage.setItem('bb_demo', '1');
        setDemoMode(true);
        const today = getHaitiDateKey();
        const du = {
          uid: asAdmin ? 'demo_admin' : 'demo_player_1',
          email: asAdmin ? ADMIN_EMAIL : 'jwè.ayiti@example.ht',
          pseudo: asAdmin ? 'Admin Pierre' : 'AyitiBubble',
          points: 3400, htgBalance: 145, level: 5, streak: 3, lives: 5,
          lastLifeRegenAt: Date.now(), dailyPointsEarned: 450, lastActiveDate: today,
          lastChestDate: '', wheelFreeDate: '', wheelAdSpinsToday: 0, wheelExtraSpins: 1,
          missions: { date: today, levelsPlayed: 2, bubblesPopped: 74, adsWatched: 1, claimed: { play3: false, pop100: false, watch3: false } },
          inventory: { bomb: 2, rainbow: 2, laser: 2 },
          vipUntil: 0, noAdsUntil: 0, referralCode: 'AYIT-8842', isSuspended: false,
          totalPopped: 640, gamesPlayed: 14, lastWithdrawalDate: '', createdAt: Date.now() - 5 * 86400000
        };
        localStorage.setItem('bb_demo_user', JSON.stringify(du));
        setAuthUser({ uid: du.uid, email: du.email });
        setUserDoc(du);
        setLoading(false);
      }, []);

      const loginWithEmail = async (email, pw) => fb.signInWithEmailAndPassword(fb.auth, email.trim(), pw);

      const registerWithEmail = async (email, pw, pseudo, refCode) => {
        localStorage.setItem('bb_reg_meta', JSON.stringify({
          pseudo: pseudo.trim().slice(0, 18),
          refCode: (refCode || '').trim().toUpperCase()
        }));
        try {
          await fb.createUserWithEmailAndPassword(fb.auth, email.trim(), pw);
        } catch (err) {
          localStorage.removeItem('bb_reg_meta');
          throw err;
        }
      };

      const loginWithGoogle = async () => {
        try { await fb.signInWithPopup(fb.auth, fb.googleProvider); }
        catch (err) {
          if (err?.code === 'auth/popup-blocked' || err?.code === 'auth/operation-not-supported-in-this-environment') {
            await fb.signInWithRedirect(fb.auth, fb.googleProvider);
          } else throw err;
        }
      };

      const logout = async () => {
        if (demoMode || !fb?.configured) {
          localStorage.removeItem('bb_demo_user');
          localStorage.removeItem('bb_demo');
          setDemoMode(false);
          setAuthUser(null);
          setUserDoc(null);
          return;
        }
        await fb.signOut(fb.auth);
      };

      const recordAdWatched = useCallback(async () => {
        if (!userDoc) return;
        const m = userDoc.missions || { date: getHaitiDateKey(), levelsPlayed: 0, bubblesPopped: 0, adsWatched: 0, claimed: {} };
        await patchUser({ missions: { ...m, adsWatched: (m.adsWatched || 0) + 1 } });
        await incrementDailyStat({ adViews: 1 });
      }, [userDoc, patchUser, incrementDailyStat]);

      const convertPointsToHtg = async (pts) => {
        const rate = appConfig.pointsPerHtg || 2000;
        const amt = Math.floor(pts);
        if (!userDoc || amt < rate || amt > userDoc.points) return false;
        const gain = Number((amt / rate).toFixed(2));
        await patchUser({ points: userDoc.points - amt, htgBalance: Number(((userDoc.htgBalance || 0) + gain).toFixed(2)) });
        await logTransaction('convert', `+${gain} HTG`, `${amt} pts → ${gain} HTG`);
        return true;
      };

      const requestWithdrawal = async (phone, amountHtg) => {
        const min = appConfig.minWithdrawalHtg || 100;
        const today = getHaitiDateKey();
        if (getDaysOld(userDoc.createdAt) < 3) throw new Error(t.wallet.ruleAge);
        if (userDoc.lastWithdrawalDate === today) throw new Error(t.wallet.ruleDaily);
        if (amountHtg < min || amountHtg > userDoc.htgBalance) throw new Error('Montan envalid');
        const cleanPhone = phone.replace(/\D/g, '');
        if (cleanPhone.length !== 8) throw new Error('Nimewo MonCash: 8 chif obligatwa');

        await patchUser({ htgBalance: Number((userDoc.htgBalance - amountHtg).toFixed(2)), lastWithdrawalDate: today });
        const payload = { uid: userDoc.uid, pseudo: userDoc.pseudo, phone: cleanPhone, amountHtg, status: 'pending', createdAt: (demoMode || !fb?.configured) ? Date.now() : fb.serverTimestamp() };
        if (demoMode || !fb?.configured) {
          setWithdrawals(prev => {
            const nxt = [{ id: 'wd_' + Date.now(), ...payload }, ...prev];
            localStorage.setItem('bb_demo_wd', JSON.stringify(nxt));
            return nxt;
          });
        } else {
          await fb.addDoc(fb.collection(fb.db, 'withdrawals'), payload);
        }
        await logTransaction('withdraw_req', `-${amountHtg} HTG`, `MonCash ${cleanPhone}`);
        await incrementDailyStat({ htgDistributed: amountHtg });
      };

      const purchaseShopItem = async (item, method, mcData = null) => {
        if (!userDoc || !item.active || item.stock <= 0) throw new Error(t.shop.outOfStock);
        if (method === 'points') {
          if (userDoc.points < item.pointsPrice) throw new Error(t.shop.notEnoughPts);
          const inv = { ...(userDoc.inventory || { bomb: 0, rainbow: 0, laser: 0 }) };
          const patch = { points: userDoc.points - item.pointsPrice };
          if (item.id === 'lives_5') patch.lives = Math.min(10, (userDoc.lives || 0) + item.qty);
          if (item.id === 'bomb_3') patch.inventory = { ...inv, bomb: (inv.bomb || 0) + item.qty };
          if (item.id === 'rainbow_3') patch.inventory = { ...inv, rainbow: (inv.rainbow || 0) + item.qty };
          if (item.id === 'laser_3') patch.inventory = { ...inv, laser: (inv.laser || 0) + item.qty };
          if (item.id === 'wheel_3') patch.wheelExtraSpins = (userDoc.wheelExtraSpins || 0) + item.qty;
          if (item.id === 'vip_7d') patch.vipUntil = Math.max(Date.now(), userDoc.vipUntil || 0) + item.qty * 86400000;
          if (item.id === 'noads_30d') patch.noAdsUntil = Math.max(Date.now(), userDoc.noAdsUntil || 0) + item.qty * 86400000;
          await patchUser(patch);
          await logTransaction('shop_pts', `-${item.pointsPrice} pts`, item.id);
          return;
        }
        const orderDoc = {
          uid: userDoc.uid, pseudo: userDoc.pseudo, itemId: item.id, qty: item.qty,
          paymentMethod: 'moncash', amountHtg: item.htgPrice, phone: mcData.phone.replace(/\D/g, ''),
          moncashTxId: mcData.txId.trim(), status: 'pending', createdAt: (demoMode || !fb?.configured) ? Date.now() : fb.serverTimestamp()
        };
        if (demoMode || !fb?.configured) {
          setOrders(prev => {
            const nxt = [{ id: 'ord_' + Date.now(), ...orderDoc }, ...prev];
            localStorage.setItem('bb_demo_orders', JSON.stringify(nxt));
            return nxt;
          });
        } else {
          await fb.addDoc(fb.collection(fb.db, 'shop_orders'), orderDoc);
        }
        await logTransaction('shop_mc', `${item.htgPrice} HTG`, `${item.id} (${mcData.txId})`);
      };

      const triggerLevel5ReferralIfAny = useCallback(async (newLevel) => {
        if (!userDoc || newLevel < 5 || !userDoc.referredByUid || demoMode || !fb?.configured) return;
        try {
          await fb.setDoc(fb.doc(fb.db, 'referral_rewards', userDoc.uid), {
            refereeUid: userDoc.uid, refereePseudo: userDoc.pseudo, referrerUid: userDoc.referredByUid,
            bonusPoints: appConfig.referralBonusPoints || 400, status: 'ready', createdAt: fb.serverTimestamp()
          });
        } catch {}
      }, [userDoc, demoMode, fb, appConfig.referralBonusPoints]);

      const claimPendingReferrals = async () => {
        if (!userDoc || pendingReferrals.length === 0 || demoMode || !fb?.configured) return 0;
        let total = 0;
        let cnt = userDoc.referralClaimedCount || 0;
        const maxCnt = appConfig.referralMaxCount || 25;
        for (const r of pendingReferrals) {
          if (cnt >= maxCnt) break;
          await fb.updateDoc(fb.doc(fb.db, 'referral_rewards', r.id), { status: 'claimed' });
          total += r.bonusPoints || appConfig.referralBonusPoints || 400;
          cnt++;
        }
        if (total > 0) {
          await patchUser({ points: (userDoc.points || 0) + total, referralClaimedCount: cnt });
          await logTransaction('referral', `+${total} pts`, 'Parennaj Nivo 5');
        }
        return total;
      };

      const isAdmin = Boolean(
        (authUser?.email && authUser.email.toLowerCase() === ADMIN_EMAIL) ||
        (userDoc?.email && userDoc.email.toLowerCase() === ADMIN_EMAIL)
      );

      return (
        <AppContext.Provider value={{
          fb, lang, toggleLang, t, demoMode, setDemoMode, authUser, userDoc, isAdmin,
          appConfig, setAppConfig, transactions, withdrawals, orders, pendingReferrals,
          setTodayGlobalStats, getEffectiveDailyCap, loading, toast, showToast,
          patchUser, awardPoints, recordAdWatched, loginDemo, loginWithEmail,
          registerWithEmail, loginWithGoogle, logout, convertPointsToHtg,
          requestWithdrawal, purchaseShopItem, triggerLevel5ReferralIfAny, claimPendingReferrals
        }}>
          {children}
        </AppContext.Provider>
      );
    }

    // ==================== COMPOSANT PUB (ADSENSE / APERÇU) ====================
    function AdSlot({ open, onClose, onReward, rewardLabel }) {
      const { appConfig, userDoc, recordAdWatched, t } = useApp();
      const [sec, setSec] = useState(5);
      const [ready, setReady] = useState(false);
      const hasNoAds = (userDoc?.noAdsUntil || 0) > Date.now();
      const pubId = (appConfig?.adPublisherId || '').trim();

      useEffect(() => {
        if (!open || hasNoAds || !pubId) return;
        if (!document.getElementById('adsense-script')) {
          const s = document.createElement('script');
          s.id = 'adsense-script';
          s.async = true;
          s.crossOrigin = 'anonymous';
          s.src = `https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=${encodeURIComponent(pubId)}`;
          document.head.appendChild(s);
        }
        try { (window.adsbygoogle = window.adsbygoogle || []).push({}); } catch {}
      }, [open, hasNoAds, pubId]);

      useEffect(() => {
        if (!open) return;
        if (hasNoAds) { setSec(0); setReady(true); return; }
        setSec(5); setReady(false);
        const iv = setInterval(() => {
          setSec(s => { if (s <= 1) { clearInterval(iv); setReady(true); return 0; } return s - 1; });
        }, 1000);
        return () => clearInterval(iv);
      }, [open, hasNoAds]);

      if (!open) return null;

      const handleClaim = async () => {
        await recordAdWatched();
        onReward();
        onClose();
      };

      return (
        <div className="fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-4">
          <div className="neon-card w-full max-w-sm rounded-3xl p-5 relative">
            <button onClick={onClose} className="absolute top-4 right-4 p-1.5 rounded-full bg-white/10"><Icons.X className="w-4 h-4" /></button>
            <div className="flex items-center gap-2 text-cyan-300 font-bold text-sm mb-3">
              <Icons.Tv className="w-5 h-5" /><span>{t.ads.slotLabel}</span>
            </div>
            {hasNoAds ? (
              <div className="bg-emerald-500/15 border border-emerald-400/40 rounded-2xl p-4 text-center space-y-2 mb-4">
                <Icons.Sparkles className="w-8 h-8 text-emerald-400 mx-auto" />
                <p className="text-sm text-emerald-200">{t.ads.noAdsVip}</p>
              </div>
            ) : (
              <div className="rounded-2xl bg-[#0b0618] border border-purple-500/30 p-4 mb-4 text-center min-h-[150px] flex flex-col items-center justify-center">
                {pubId ? (
                  <div className="w-full overflow-hidden">
                    <ins className="adsbygoogle" style={{ display: 'block', minHeight: '120px' }} data-ad-client={pubId} data-ad-format="auto" data-full-width-responsive="true" />
                  </div>
                ) : (
                  <div className="space-y-2">
                    <div className="w-12 h-12 rounded-2xl bg-purple-600/30 border border-purple-400/40 flex items-center justify-center mx-auto">
                      <Icons.Tv className="w-6 h-6 text-fuchsia-300 animate-pulse" />
                    </div>
                    <p className="text-sm font-semibold">{ready ? t.ads.rewardReady : `${t.ads.watching} (${sec}s)`}</p>
                    <p className="text-[11px] text-purple-200/65">{t.ads.unconfiguredNote}</p>
                  </div>
                )}
              </div>
            )}
            {rewardLabel && <div className="text-center text-xs font-bold text-amber-300 mb-3">🎁 {rewardLabel}</div>}
            <button disabled={!ready} onClick={handleClaim} className="neon-btn w-full py-3.5 rounded-2xl font-bold flex items-center justify-center gap-2">
              <Icons.Check className="w-5 h-5" />
              <span>{ready ? t.ads.claimReward : `${t.ads.wait} (${sec}s)`}</span>
            </button>
          </div>
        </div>
      );
    }

    // ==================== MOTEUR JEU BUBBLE BLAST (CANVAS 60FPS) ====================
    const CW = 360, CH = 500, BR = 19, DIAM = 38, ROW_H = 33, TOP_Y = 26, MAX_ROWS = 12, SX = 180, SY = CH - 34;
    const BCOLORS = [
      { id: 0, fill: '#ec4899', light: '#fbcfe8', dark: '#831843' },
      { id: 1, fill: '#22d3ee', light: '#cffafe', dark: '#155e75' },
      { id: 2, fill: '#facc15', light: '#fef9c3', dark: '#854d0e' },
      { id: 3, fill: '#a855f7', light: '#e9d5ff', dark: '#4c1d95' },
      { id: 4, fill: '#10b981', light: '#d1fae5', dark: '#065f46' }
    ];
    const rowCols = (r) => (r % 2 === 0 ? 9 : 8);
    const cellToXY = (r, c) => ({ x: 28 + (r % 2 === 1 ? BR : 0) + c * DIAM, y: TOP_Y + r * ROW_H });
    const getNeighbors = (r, c) => {
      const d = r % 2 === 0 ? [[0,-1],[0,1],[-1,-1],[-1,0],[1,-1],[1,0]] : [[0,-1],[0,1],[-1,0],[-1,1],[1,0],[1,1]];
      return d.map(([dr, dc]) => [r + dr, c + dc]).filter(([nr, nc]) => nr >= 0 && nr < MAX_ROWS && nc >= 0 && nc < rowCols(nr));
    };

    function buildBubbleSprites(dpr) {
      const sprites = {};
      const size = Math.ceil((BR + 3) * 2 * dpr);
      const half = size / 2;
      const make = (key, fn) => {
        const c = document.createElement('canvas');
        c.width = size; c.height = size;
        const ctx = c.getContext('2d');
        ctx.scale(dpr, dpr);
        fn(ctx, half / dpr);
        sprites[key] = c;
      };
      BCOLORS.forEach(col => make(`c_${col.id}`, (ctx, ctr) => {
        const g = ctx.createRadialGradient(ctr - 6, ctr - 6, 2, ctr, ctr, BR);
        g.addColorStop(0, col.light); g.addColorStop(0.42, col.fill); g.addColorStop(1, col.dark);
        ctx.beginPath(); ctx.arc(ctr, ctr, BR - 1, 0, Math.PI * 2); ctx.fillStyle = g; ctx.fill();
        ctx.lineWidth = 1.5; ctx.strokeStyle = 'rgba(255,255,255,0.35)'; ctx.stroke();
        ctx.beginPath(); ctx.ellipse(ctr - 6, ctr - 7, 5, 3, -0.5, 0, Math.PI * 2);
        ctx.fillStyle = 'rgba(255,255,255,0.65)'; ctx.fill();
      }));
      make('bomb', (ctx, ctr) => {
        const g = ctx.createRadialGradient(ctr - 5, ctr - 5, 2, ctr, ctr, BR);
        g.addColorStop(0, '#fca5a5'); g.addColorStop(0.5, '#dc2626'); g.addColorStop(1, '#111827');
        ctx.beginPath(); ctx.arc(ctr, ctr, BR - 1, 0, Math.PI * 2); ctx.fillStyle = g; ctx.fill();
        ctx.lineWidth = 2; ctx.strokeStyle = '#facc15'; ctx.stroke();
        ctx.fillStyle = '#fff'; ctx.font = 'bold 16px sans-serif'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
        ctx.fillText('💣', ctr, ctr + 1);
      });
      make('rainbow', (ctx, ctr) => {
        const g = ctx.createConicGradient(0, ctr, ctr);
        g.addColorStop(0, '#ec4899'); g.addColorStop(0.25, '#facc15'); g.addColorStop(0.5, '#10b981'); g.addColorStop(0.75, '#22d3ee'); g.addColorStop(1, '#ec4899');
        ctx.beginPath(); ctx.arc(ctr, ctr, BR - 1, 0, Math.PI * 2); ctx.fillStyle = g; ctx.fill();
        ctx.lineWidth = 2; ctx.strokeStyle = '#fff'; ctx.stroke();
        ctx.beginPath(); ctx.arc(ctr, ctr, 6, 0, Math.PI * 2); ctx.fillStyle = 'rgba(255,255,255,0.85)'; ctx.fill();
      });
      return sprites;
    }

    function generateLevelGrid(level) {
      const rowsCount = Math.min(8, 4 + Math.floor((level - 1) / 3));
      const grid = Array.from({ length: MAX_ROWS }, (_, r) => Array(rowCols(r)).fill(null));
      let seed = level * 9301 + 49297;
      const rand = () => { seed = (seed * 9301 + 49297) % 233280; return seed / 233280; };
      for (let r = 0; r < rowsCount; r++) {
        for (let c = 0; c < rowCols(r); c++) {
          if (r >= 2 && level > 1 && rand() < 0.14) continue;
          grid[r][c] = { color: Math.floor(rand() * BCOLORS.length) };
        }
      }
      return grid;
    }

    function BubbleCanvas({ level, disabled, inventory, onUseBooster, onBubblePopped, onLevelEnd }) {
      const { t } = useApp();
      const canvasRef = useRef(null);
      const spritesRef = useRef(null);
      const stRef = useRef(null);
      const [hud, setHud] = useState({ score: 0, shotsLeft: 30, nextColor: 1, laserActive: false });

      const pickAvail = useCallback((grid) => {
        const s = new Set();
        for (let r = 0; r < MAX_ROWS; r++) for (let c = 0; c < rowCols(r); c++) if (grid[r][c]) s.add(grid[r][c].color);
        const a = Array.from(s);
        return a.length ? a[Math.floor(Math.random() * a.length)] : Math.floor(Math.random() * BCOLORS.length);
      }, []);

      const syncHud = useCallback(() => {
        const st = stRef.current;
        if (st) setHud({ score: st.score, shotsLeft: st.shotsLeft, nextColor: st.nextColor, laserActive: st.laserActive });
      }, []);

      useEffect(() => {
        const grid = generateLevelGrid(level);
        const maxShots = Math.max(22, 34 - Math.floor(level / 4));
        const cur = pickAvail(grid);
        const nxt = pickAvail(grid);
        stRef.current = {
          grid, score: 0, shotsLeft: maxShots, maxShots,
          current: { kind: 'color', color: cur }, nextColor: nxt,
          projectile: null, falling: [], particles: [],
          aiming: false, aimAngle: -Math.PI / 2, laserActive: false, ended: false, combo: 0
        };
        setHud({ score: 0, shotsLeft: maxShots, nextColor: nxt, laserActive: false });
      }, [level, pickAvail]);

      const swapBubble = () => {
        const st = stRef.current;
        if (!st || st.projectile || st.ended || disabled || st.current.kind !== 'color') return;
        const tmp = st.current.color; st.current.color = st.nextColor; st.nextColor = tmp;
        sound.tap(); syncHud();
      };

      const activateBooster = async (kind) => {
        const st = stRef.current;
        if (!st || st.projectile || st.ended || disabled || (inventory?.[kind] || 0) <= 0) return;
        if (kind === 'laser') {
          if (st.laserActive) return;
          if (!(await onUseBooster('laser'))) return;
          st.laserActive = true; sound.tap(); syncHud(); return;
        }
        if (st.current.kind !== 'color') return;
        if (!(await onUseBooster(kind))) return;
        st.current = { kind, color: st.current.color }; sound.tap(); syncHud();
      };

      useEffect(() => {
        const canvas = canvasRef.current;
        if (!canvas) return;
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        canvas.width = CW * dpr; canvas.height = CH * dpr;
        const ctx = canvas.getContext('2d');
        spritesRef.current = buildBubbleSprites(dpr);
        let rafId, lastTime = performance.now();

        const spawnPts = (x, y, hex, cnt = 6) => {
          const st = stRef.current;
          for (let i = 0; i < cnt; i++) {
            const a = Math.random() * Math.PI * 2, sp = 1.5 + Math.random() * 3.2;
            st.particles.push({ x, y, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp, life: 1, color: hex });
          }
        };

        const bestCell = (px, py) => {
          const st = stRef.current;
          let best = null, bd = Infinity;
          for (let r = 0; r < MAX_ROWS; r++) for (let c = 0; c < rowCols(r); c++) {
            if (st.grid[r][c]) continue;
            const p = cellToXY(r, c);
            const d = Math.hypot(px - p.x, py - p.y);
            if (d < bd) { bd = d; best = [r, c]; }
          }
          return best;
        };

        const resolveSnap = (proj) => {
          const st = stRef.current;
          const cell = bestCell(proj.x, proj.y);
          if (!cell) { st.ended = true; sound.lose(); onLevelEnd({ won: false, score: st.score, stars: 0 }); return; }
          const [r, c] = cell;
          const pos = cellToXY(r, c);
          let popped = 0;

          if (proj.kind === 'bomb') {
            sound.bomb(); spawnPts(pos.x, pos.y, '#facc15', 16);
            for (let rr = 0; rr < MAX_ROWS; rr++) for (let cc = 0; cc < rowCols(rr); cc++) {
              if (!st.grid[rr][cc]) continue;
              const p = cellToXY(rr, cc);
              if (Math.hypot(p.x - pos.x, p.y - pos.y) <= BR * 4.4) {
                spawnPts(p.x, p.y, BCOLORS[st.grid[rr][cc].color].fill, 4);
                st.grid[rr][cc] = null; popped++;
              }
            }
          } else if (proj.kind === 'rainbow') {
            const neigh = getNeighbors(r, c).filter(([nr, nc]) => st.grid[nr][nc]);
            const cols = new Set(neigh.map(([nr, nc]) => st.grid[nr][nc].color));
            const toPop = new Set();
            cols.forEach(tc => {
              const vis = new Set(), q = [];
              neigh.forEach(([nr, nc]) => { if (st.grid[nr][nc]?.color === tc) { vis.add(`${nr},${nc}`); q.push([nr, nc]); } });
              while (q.length) {
                const [cr, cc] = q.shift();
                getNeighbors(cr, cc).forEach(([nr, nc]) => {
                  const k = `${nr},${nc}`;
                  if (!vis.has(k) && st.grid[nr][nc]?.color === tc) { vis.add(k); q.push([nr, nc]); }
                });
              }
              if (vis.size >= 2) vis.forEach(k => toPop.add(k));
            });
            if (toPop.size > 0) {
              sound.pop(3); spawnPts(pos.x, pos.y, '#fff', 10);
              toPop.forEach(k => {
                const [pr, pc] = k.split(',').map(Number);
                const p = cellToXY(pr, pc);
                spawnPts(p.x, p.y, BCOLORS[st.grid[pr][pc].color].fill, 4);
                st.grid[pr][pc] = null; popped++;
              });
            } else {
              st.grid[r][c] = { color: neigh.length ? st.grid[neigh[0][0]][neigh[0][1]].color : proj.color };
            }
          } else {
            st.grid[r][c] = { color: proj.color };
            const vis = new Set([`${r},${c}`]), q = [[r, c]];
            while (q.length) {
              const [cr, cc] = q.shift();
              getNeighbors(cr, cc).forEach(([nr, nc]) => {
                const k = `${nr},${nc}`;
                if (!vis.has(k) && st.grid[nr][nc]?.color === proj.color) { vis.add(k); q.push([nr, nc]); }
              });
            }
            if (vis.size >= 3) {
              st.combo += 1; sound.pop(st.combo);
              vis.forEach(k => {
                const [pr, pc] = k.split(',').map(Number);
                const p = cellToXY(pr, pc);
                spawnPts(p.x, p.y, BCOLORS[st.grid[pr][pc].color].fill, 4);
                st.grid[pr][pc] = null; popped++;
              });
            } else { st.combo = 0; sound.tap(); }
          }

          // Bulles orphelines
          let dropped = 0;
          const conn = new Set(), qc = [];
          for (let c0 = 0; c0 < rowCols(0); c0++) if (st.grid[0][c0]) { conn.add(`0,${c0}`); qc.push([0, c0]); }
          while (qc.length) {
            const [cr, cc] = qc.shift();
            getNeighbors(cr, cc).forEach(([nr, nc]) => {
              const k = `${nr},${nc}`;
              if (!conn.has(k) && st.grid[nr][nc]) { conn.add(k); qc.push([nr, nc]); }
            });
          }
          for (let rr = 0; rr < MAX_ROWS; rr++) for (let cc = 0; cc < rowCols(rr); cc++) {
            if (st.grid[rr][cc] && !conn.has(`${rr},${cc}`)) {
              const p = cellToXY(rr, cc);
              st.falling.push({ x: p.x, y: p.y, vy: 1.5, vx: (Math.random() - 0.5) * 2, color: st.grid[rr][cc].color });
              st.grid[rr][cc] = null; dropped++;
            }
          }

          if (popped + dropped > 0) {
            st.score += popped * 15 + dropped * 30 + st.combo * 10;
            onBubblePopped(popped + dropped);
          }

          let rem = 0, danger = false;
          for (let rr = 0; rr < MAX_ROWS; rr++) for (let cc = 0; cc < rowCols(rr); cc++) {
            if (st.grid[rr][cc]) { rem++; if (rr >= MAX_ROWS - 1) danger = true; }
          }
          if (rem === 0) {
            st.ended = true;
            st.score += st.shotsLeft * 25;
            const ratio = st.shotsLeft / st.maxShots;
            const stars = ratio >= 0.4 ? 3 : ratio >= 0.2 ? 2 : 1;
            sound.win(); syncHud(); onLevelEnd({ won: true, score: st.score, stars }); return;
          }
          if (danger || st.shotsLeft <= 0) {
            st.ended = true; sound.lose(); syncHud(); onLevelEnd({ won: false, score: st.score, stars: 0 }); return;
          }
          st.current = { kind: 'color', color: st.nextColor };
          st.nextColor = pickAvail(st.grid);
          syncHud();
        };

        const tick = (now) => {
          const dt = Math.min((now - lastTime) / 16.667, 2.5);
          lastTime = now;
          const st = stRef.current, sp = spritesRef.current;
          if (st && sp) {
            if (st.projectile && !st.ended) {
              const p = st.projectile, spd = 13.5 * dt, steps = Math.max(1, Math.ceil(spd / 4)), sd = spd / steps;
              let hit = false;
              for (let s = 0; s < steps; s++) {
                p.x += p.vx * sd; p.y += p.vy * sd;
                if (p.x <= BR) { p.x = BR; p.vx = Math.abs(p.vx); sound.bounce(); }
                else if (p.x >= CW - BR) { p.x = CW - BR; p.vx = -Math.abs(p.vx); sound.bounce(); }
                if (p.y <= TOP_Y) { p.y = TOP_Y; hit = true; break; }
                for (let rr = 0; rr < MAX_ROWS && !hit; rr++) for (let cc = 0; cc < rowCols(rr); cc++) {
                  if (!st.grid[rr][cc]) continue;
                  const pos = cellToXY(rr, cc);
                  if (Math.hypot(p.x - pos.x, p.y - pos.y) <= BR * 1.85) { hit = true; break; }
                }
                if (hit) break;
              }
              if (hit) { const landed = st.projectile; st.projectile = null; resolveSnap(landed); }
            }

            ctx.save();
            ctx.scale(dpr, dpr);
            ctx.clearRect(0, 0, CW, CH);
            const bg = ctx.createLinearGradient(0, 0, 0, CH);
            bg.addColorStop(0, '#13072b'); bg.addColorStop(1, '#090316');
            ctx.fillStyle = bg; ctx.fillRect(0, 0, CW, CH);

            const dy = TOP_Y + (MAX_ROWS - 1) * ROW_H - BR;
            ctx.beginPath(); ctx.moveTo(0, dy); ctx.lineTo(CW, dy);
            ctx.setLineDash([6, 6]); ctx.strokeStyle = 'rgba(236,72,153,0.35)'; ctx.stroke(); ctx.setLineDash([]);

            const sz = BR * 2 + 6, off = sz / 2;
            for (let rr = 0; rr < MAX_ROWS; rr++) for (let cc = 0; cc < rowCols(rr); cc++) {
              const b = st.grid[rr][cc];
              if (!b) continue;
              const p = cellToXY(rr, cc);
              ctx.drawImage(sp[`c_${b.color}`], p.x - off, p.y - off, sz, sz);
            }

            for (let i = st.falling.length - 1; i >= 0; i--) {
              const f = st.falling[i];
              f.vy += 0.45 * dt; f.x += f.vx * dt; f.y += f.vy * dt;
              ctx.drawImage(sp[`c_${f.color}`], f.x - off, f.y - off, sz, sz);
              if (f.y > CH + 30) st.falling.splice(i, 1);
            }

            for (let i = st.particles.length - 1; i >= 0; i--) {
              const pt = st.particles[i];
              pt.x += pt.vx * dt; pt.y += pt.vy * dt; pt.life -= 0.045 * dt;
              if (pt.life <= 0) { st.particles.splice(i, 1); continue; }
              ctx.globalAlpha = pt.life; ctx.fillStyle = pt.color;
              ctx.beginPath(); ctx.arc(pt.x, pt.y, 4 * pt.life, 0, Math.PI * 2); ctx.fill();
            }
            ctx.globalAlpha = 1;

            if (st.aiming && !st.projectile && !st.ended && !disabled) {
              let ax = SX, ay = SY, adx = Math.cos(st.aimAngle), ady = Math.sin(st.aimAngle), bnc = 0;
              const maxB = st.laserActive ? 3 : 1, maxS = st.laserActive ? 150 : 62;
              ctx.save(); ctx.beginPath(); ctx.moveTo(ax, ay);
              for (let i = 0; i < maxS; i++) {
                ax += adx * 8; ay += ady * 8;
                if (ax <= BR) { ax = BR; adx = -adx; bnc++; } else if (ax >= CW - BR) { ax = CW - BR; adx = -adx; bnc++; }
                ctx.lineTo(ax, ay);
                if (ay <= TOP_Y || bnc > maxB) break;
                let h = false;
                for (let rr = 0; rr < MAX_ROWS && !h; rr++) for (let cc = 0; cc < rowCols(rr); cc++) {
                  if (!st.grid[rr][cc]) continue;
                  const p = cellToXY(rr, cc);
                  if (Math.hypot(ax - p.x, ay - p.y) <= BR * 1.8) { h = true; break; }
                }
                if (h) break;
              }
              ctx.setLineDash(st.laserActive ? [5, 4] : [6, 8]);
              ctx.lineWidth = st.laserActive ? 2.5 : 2;
              ctx.strokeStyle = st.laserActive ? '#22d3ee' : 'rgba(255,255,255,0.65)';
              ctx.stroke();
              if (st.laserActive) {
                ctx.setLineDash([]); ctx.beginPath(); ctx.arc(ax, ay, 7, 0, Math.PI * 2);
                ctx.strokeStyle = '#facc15'; ctx.stroke();
              }
              ctx.restore();
            }

            ctx.beginPath(); ctx.arc(SX, SY, 26, 0, Math.PI * 2);
            ctx.fillStyle = 'rgba(168,85,247,0.22)'; ctx.fill();
            ctx.lineWidth = 2; ctx.strokeStyle = 'rgba(236,72,153,0.55)'; ctx.stroke();

            if (!st.projectile && !st.ended) {
              const k = st.current.kind === 'color' ? `c_${st.current.color}` : st.current.kind;
              ctx.drawImage(sp[k], SX - off, SY - off, sz, sz);
            }
            if (st.projectile) {
              const k = st.projectile.kind === 'color' ? `c_${st.projectile.color}` : st.projectile.kind;
              ctx.drawImage(sp[k], st.projectile.x - off, st.projectile.y - off, sz, sz);
            }
            ctx.restore();
          }
          rafId = requestAnimationFrame(tick);
        };
        rafId = requestAnimationFrame(tick);
        return () => cancelAnimationFrame(rafId);
      }, [disabled, onBubblePopped, onLevelEnd, pickAvail, syncHud]);

      const getPos = (e) => {
        const rect = canvasRef.current.getBoundingClientRect();
        const cx = e.touches ? e.touches[0].clientX : e.clientX;
        const cy = e.touches ? e.touches[0].clientY : e.clientY;
        return { x: ((cx - rect.left) / rect.width) * CW, y: ((cy - rect.top) / rect.height) * CH };
      };
      const setAngle = (pos) => {
        const st = stRef.current; if (!st) return;
        let a = Math.atan2(Math.min(-24, pos.y - SY), pos.x - SX);
        st.aimAngle = Math.max(-Math.PI + 0.18, Math.min(-0.18, a));
      };
      const onDown = (e) => {
        const st = stRef.current;
        if (disabled || !st || st.projectile || st.ended) return;
        try { e.currentTarget.setPointerCapture(e.pointerId); } catch {}
        st.aiming = true; setAngle(getPos(e));
      };
      const onMove = (e) => { if (stRef.current?.aiming) setAngle(getPos(e)); };
      const onUp = (e) => {
        const st = stRef.current;
        if (!st || !st.aiming || st.projectile || st.ended || disabled) return;
        try { e.currentTarget.releasePointerCapture(e.pointerId); } catch {}
        st.aiming = false;
        st.shotsLeft = Math.max(0, st.shotsLeft - 1);
        st.projectile = { x: SX, y: SY, vx: Math.cos(st.aimAngle), vy: Math.sin(st.aimAngle), kind: st.current.kind, color: st.current.color };
        sound.shoot(); syncHud();
      };

      return (
        <div className="w-full max-w-[400px] mx-auto select-none">
          <div className="flex items-center justify-between px-3 py-2 mb-1.5 rounded-2xl neon-card text-xs font-bold">
            <div><span className="text-purple-300/80">{t.play.score}: </span><span className="text-amber-300 text-sm">{hud.score}</span></div>
            <div className="px-3 py-1 rounded-full bg-purple-900/60 border border-purple-400/30">
              <span className="text-purple-200">{t.play.shots}: </span>
              <span className={hud.shotsLeft <= 5 ? 'text-rose-400 animate-pulse' : 'text-cyan-300'}>{hud.shotsLeft}</span>
            </div>
          </div>

          <div className="relative rounded-3xl overflow-hidden border-2 border-purple-500/40 shadow-[0_0_25px_rgba(168,85,247,0.3)] bg-[#090316]">
            <canvas
              ref={canvasRef}
              onPointerDown={onDown}
              onPointerMove={onMove}
              onPointerUp={onUp}
              onPointerCancel={() => { if (stRef.current) stRef.current.aiming = false; }}
              className="w-full aspect-[360/500] block touch-none cursor-crosshair"
            />
            <button onClick={swapBubble} className="absolute bottom-2.5 left-3 flex items-center gap-2 bg-[#180c34]/90 border border-purple-400/40 rounded-2xl px-2.5 py-1.5 active:scale-95">
              <span className="w-6 h-6 rounded-full border border-white/50" style={{ background: BCOLORS[hud.nextColor]?.fill || '#ec4899' }} />
              <Icons.Refresh className="w-4 h-4 text-purple-200" />
              <span className="text-[11px] font-bold">{t.play.swap}</span>
            </button>

            <div className="absolute bottom-2.5 right-3 flex items-center gap-1.5">
              <button onClick={() => activateBooster('bomb')} disabled={(inventory?.bomb || 0) <= 0} className="flex flex-col items-center justify-center w-12 h-11 rounded-xl bg-rose-950/85 border border-rose-400/45 disabled:opacity-40 active:scale-95">
                <span className="text-sm leading-none">💣</span>
                <span className="text-[10px] font-bold">{inventory?.bomb || 0}</span>
              </button>
              <button onClick={() => activateBooster('rainbow')} disabled={(inventory?.rainbow || 0) <= 0} className="flex flex-col items-center justify-center w-12 h-11 rounded-xl bg-fuchsia-950/85 border border-fuchsia-400/45 disabled:opacity-40 active:scale-95">
                <span className="text-sm leading-none">🌈</span>
                <span className="text-[10px] font-bold">{inventory?.rainbow || 0}</span>
              </button>
              <button onClick={() => activateBooster('laser')} disabled={(inventory?.laser || 0) <= 0 || hud.laserActive} className={`flex flex-col items-center justify-center w-12 h-11 rounded-xl border disabled:opacity-40 active:scale-95 ${hud.laserActive ? 'bg-cyan-500/30 border-cyan-300' : 'bg-cyan-950/85 border-cyan-400/45'}`}>
                <span className="text-sm leading-none">🎯</span>
                <span className="text-[10px] font-bold">{inventory?.laser || 0}</span>
              </button>
            </div>
          </div>
        </div>
      );
    }

    // ==================== MODALES QUOTIDIENNES (COFFRE & ROUE) ====================
    function DailyModal({ open, onClose }) {
      const { userDoc, appConfig, patchUser, awardPoints, t, showToast } = useApp();
      const [adOpen, setAdOpen] = useState(false);
      if (!open || !userDoc) return null;
      const today = getHaitiDateKey();
      const claimed = userDoc.lastChestDate === today;
      const rewards = appConfig.dailyRewards || [50, 80, 120, 170, 230, 320, 500];
      const streak = userDoc.streak || 0;
      const idx = claimed ? Math.max(0, (streak - 1) % 7) : streak % 7;

      const handleOpen = async (mult = 1) => {
        if (claimed) return;
        const g = await awardPoints((rewards[idx] || 50) * mult, `Coffre Jour ${idx + 1}`);
        await patchUser({ lastChestDate: today, streak: streak + 1 });
        showToast(`+${g} pts !`, 'success');
      };

      return (
        <div className="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
          <div className="neon-card w-full max-w-sm rounded-3xl p-5 relative">
            <button onClick={onClose} className="absolute top-4 right-4 p-1.5 rounded-full bg-white/10"><Icons.X className="w-4 h-4" /></button>
            <div className="flex items-center gap-2.5 mb-3">
              <div className="p-2.5 rounded-2xl bg-amber-500/20 border border-amber-400/40"><Icons.Gift className="w-6 h-6 text-amber-300" /></div>
              <div>
                <h3 className="font-extrabold text-base">{t.missions.dailyChestTitle}</h3>
                <p className="text-xs text-orange-300 font-bold">🔥 {t.missions.streak}: {streak}</p>
              </div>
            </div>
            <div className="grid grid-cols-4 gap-2 my-3">
              {rewards.map((pts, i) => {
                const done = claimed ? i <= idx : i < idx;
                const isToday = !claimed && i === idx;
                return (
                  <div key={i} className={`rounded-2xl p-2 text-center border ${isToday ? 'bg-amber-500/20 border-amber-400' : done ? 'bg-emerald-500/15 border-emerald-400/40' : 'bg-white/5 border-white/10 opacity-70'} ${i === 6 ? 'col-span-2' : ''}`}>
                    <div className="text-[10px] text-purple-200/70 font-bold">J{i + 1}</div>
                    <div className="text-sm font-black text-amber-300">+{pts}</div>
                  </div>
                );
              })}
            </div>
            {claimed ? (
              <div className="w-full py-3 rounded-2xl bg-emerald-500/20 border border-emerald-400/30 text-center text-sm font-bold text-emerald-300">✓ {t.missions.claimedToday}</div>
            ) : (
              <div className="space-y-2">
                <button onClick={() => handleOpen(1)} className="neon-btn w-full py-3 rounded-2xl font-bold text-sm">{t.missions.openChest} (+{rewards[idx]} pts)</button>
                <button onClick={() => setAdOpen(true)} className="gold-btn w-full py-3 rounded-2xl font-bold text-sm text-slate-950">📺 x2 Pwen ak Piblisite (+{rewards[idx] * 2} pts)</button>
              </div>
            )}
          </div>
          <AdSlot open={adOpen} onClose={() => setAdOpen(false)} rewardLabel={`x2 Coffre (+${rewards[idx] * 2} pts)`} onReward={() => handleOpen(2)} />
        </div>
      );
    }

    const WHEEL_SEGS = [
      { label: '30 pts', pts: 30, color: '#9333ea', weight: 32 },
      { label: '60 pts', pts: 60, color: '#db2777', weight: 25 },
      { label: '100 pts', pts: 100, color: '#0891b2', weight: 18 },
      { label: '15 pts', pts: 15, color: '#4c1d95', weight: 15 },
      { label: '+1 💣', booster: 'bomb', color: '#ea580c', weight: 6 },
      { label: '250 pts', pts: 250, color: '#ca8a04', weight: 4 }
    ];

    function LuckyWheelModal({ open, onClose }) {
      const { userDoc, patchUser, awardPoints, t, showToast } = useApp();
      const [spinning, setSpinning] = useState(false);
      const [rot, setRot] = useState(0);
      const [adOpen, setAdOpen] = useState(false);
      if (!open || !userDoc) return null;

      const today = getHaitiDateKey();
      const freeOk = userDoc.wheelFreeDate !== today;
      const extra = userDoc.wheelExtraSpins || 0;
      const canSpin = freeOk || extra > 0;

      const handleSpin = async () => {
        if (!canSpin || spinning) return;
        setSpinning(true); sound.tap();
        const tot = WHEEL_SEGS.reduce((a, s) => a + s.weight, 0);
        let r = Math.random() * tot, winIdx = 0;
        for (let i = 0; i < WHEEL_SEGS.length; i++) { r -= WHEEL_SEGS[i].weight; if (r <= 0) { winIdx = i; break; } }
        const sl = 360 / WHEEL_SEGS.length;
        setRot(prev => prev + 360 * 5 + (360 - winIdx * sl - sl / 2));

        if (freeOk) await patchUser({ wheelFreeDate: today });
        else await patchUser({ wheelExtraSpins: Math.max(0, extra - 1) });

        setTimeout(async () => {
          const seg = WHEEL_SEGS[winIdx];
          if (seg.pts) { const g = await awardPoints(seg.pts, 'Wou Chans'); showToast(`🎡 +${g} pts !`, 'success'); }
          else if (seg.booster) {
            const inv = { ...(userDoc.inventory || { bomb: 0, rainbow: 0, laser: 0 }) };
            inv[seg.booster] = (inv[seg.booster] || 0) + 1;
            await patchUser({ inventory: inv });
            showToast(`🎡 +1 ${seg.label} !`, 'success');
          }
          sound.win(); setSpinning(false);
        }, 3200);
      };

      return (
        <div className="fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-4">
          <div className="neon-card w-full max-w-sm rounded-3xl p-5 relative text-center">
            <button onClick={onClose} className="absolute top-4 right-4 p-1.5 rounded-full bg-white/10"><Icons.X className="w-4 h-4" /></button>
            <h3 className="font-extrabold text-lg mb-4">🎡 {t.missions.wheelTitle}</h3>
            <div className="relative w-52 h-52 mx-auto mb-4">
              <div className="absolute -top-3 left-1/2 -translate-x-1/2 z-20 w-0 h-0 border-l-[10px] border-r-[10px] border-t-[18px] border-l-transparent border-r-transparent border-t-amber-400" />
              <svg viewBox="0 0 200 200" className="w-full h-full rounded-full border-4 border-amber-400 transition-transform duration-[3200ms] ease-out" style={{ transform: `rotate(${rot}deg)` }}>
                {WHEEL_SEGS.map((seg, i) => {
                  const ang = 360 / WHEEL_SEGS.length;
                  const s = (i * ang - 90) * Math.PI / 180, e = ((i + 1) * ang - 90) * Math.PI / 180;
                  const mid = ((i + 0.5) * ang - 90) * Math.PI / 180;
                  const tx = 100 + 62 * Math.cos(mid), ty = 100 + 62 * Math.sin(mid);
                  return (
                    <g key={i}>
                      <path d={`M100,100 L${100 + 100 * Math.cos(s)},${100 + 100 * Math.sin(s)} A100,100 0 0,1 ${100 + 100 * Math.cos(e)},${100 + 100 * Math.sin(e)} Z`} fill={seg.color} stroke="#090414" strokeWidth="2" />
                      <text x={tx} y={ty} fill="#fff" fontSize="11" fontWeight="bold" textAnchor="middle" dominantBaseline="middle" transform={`rotate(${(i + 0.5) * ang}, ${tx}, ${ty})`}>{seg.label}</text>
                    </g>
                  );
                })}
              </svg>
            </div>
            <div className="text-xs text-purple-200 mb-3">{freeOk ? `✨ ${t.missions.freeSpin}` : `🎟️ Extra: ${extra}`}</div>
            <div className="space-y-2">
              <button disabled={!canSpin || spinning} onClick={handleSpin} className="neon-btn w-full py-3 rounded-2xl font-bold">{spinning ? '...' : t.missions.spinNow}</button>
              <button disabled={spinning} onClick={() => setAdOpen(true)} className="w-full py-2.5 rounded-2xl bg-cyan-500/20 border border-cyan-400/40 text-cyan-200 font-bold text-xs flex items-center justify-center gap-2">
                <Icons.Tv className="w-4 h-4" />{t.missions.adSpin}
              </button>
            </div>
          </div>
          <AdSlot open={adOpen} onClose={() => setAdOpen(false)} rewardLabel="+1 Tou Wou Chans" onReward={async () => { await patchUser({ wheelExtraSpins: (userDoc.wheelExtraSpins || 0) + 1 }); showToast('+1 Tou Wou Chans!', 'success'); }} />
        </div>
      );
    }

    // ==================== ÉCRAN CONNEXION / INSCRIPTION ====================
    function AuthScreen() {
      const { fb, t, lang, toggleLang, loginWithEmail, registerWithEmail, loginWithGoogle, loginDemo, setDemoMode } = useApp();
      const [isReg, setIsReg] = useState(false);
      const [email, setEmail] = useState('');
      const [pw, setPw] = useState('');
      const [pseudo, setPseudo] = useState('');
      const [ref, setRef] = useState('');
      const [err, setErr] = useState('');
      const [busy, setBusy] = useState(false);

      const hasFb = Boolean(fb?.configured);

      const onSubmit = async (e) => {
        e.preventDefault(); setErr('');
        if (!email || !pw || (isReg && !pseudo)) { setErr(t.auth.errorEmpty); return; }
        setBusy(true);
        try {
          setDemoMode(false); localStorage.removeItem('bb_demo');
          if (isReg) await registerWithEmail(email, pw, pseudo, ref);
          else await loginWithEmail(email, pw);
        } catch (ex) { setErr(ex?.message || 'Erreur'); }
        finally { setBusy(false); }
      };

      const onGoogle = async () => {
        setErr(''); setBusy(true);
        try { setDemoMode(false); localStorage.removeItem('bb_demo'); await loginWithGoogle(); }
        catch (ex) { setErr(ex?.message || 'Erreur Google'); }
        finally { setBusy(false); }
      };

      return (
        <div className="min-h-screen flex flex-col justify-center px-4 py-8 max-w-md mx-auto">
          <div className="flex justify-end mb-4">
            <button onClick={toggleLang} className="flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-purple-900/60 border border-purple-400/35 text-xs font-bold">
              <Icons.Globe className="w-3.5 h-3.5 text-cyan-300" />
              <span>{lang === 'ht' ? 'Kreyòl 🇭🇹' : 'Français 🇫🇷'}</span>
            </button>
          </div>
          <div className="text-center mb-6">
            <div className="w-16 h-16 rounded-3xl bg-gradient-to-br from-fuchsia-500 to-purple-700 flex items-center justify-center mx-auto mb-3 shadow-lg">
              <Icons.Sparkles className="w-8 h-8 text-amber-300" />
            </div>
            <h1 className="text-2xl font-black bg-gradient-to-r from-fuchsia-400 via-amber-300 to-cyan-300 bg-clip-text text-transparent">{t.appName}</h1>
            <p className="text-xs text-purple-200/80 mt-1">{t.tagline}</p>
          </div>

          <div className="neon-card rounded-3xl p-5 space-y-4">
            {hasFb ? (
              <>
                <form onSubmit={onSubmit} className="space-y-3">
                  {isReg && <input type="text" placeholder={t.auth.pseudo} value={pseudo} onChange={e => setPseudo(e.target.value)} className="w-full px-4 py-3 rounded-2xl bg-black/40 border border-purple-500/30 text-sm" />}
                  <input type="email" placeholder={t.auth.email} value={email} onChange={e => setEmail(e.target.value)} className="w-full px-4 py-3 rounded-2xl bg-black/40 border border-purple-500/30 text-sm" />
                  <input type="password" placeholder={t.auth.password} value={pw} onChange={e => setPw(e.target.value)} className="w-full px-4 py-3 rounded-2xl bg-black/40 border border-purple-500/30 text-sm" />
                  {isReg && <input type="text" placeholder={t.auth.referralOpt} value={ref} onChange={e => setRef(e.target.value)} className="w-full px-4 py-3 rounded-2xl bg-black/40 border border-purple-500/30 text-sm uppercase" />}
                  {err && <div className="text-xs text-rose-400 bg-rose-500/10 border border-rose-500/30 rounded-xl p-2.5">{err}</div>}
                  <button disabled={busy} type="submit" className="neon-btn w-full py-3.5 rounded-2xl font-bold text-base">{isReg ? t.auth.register : t.auth.login}</button>
                </form>
                <button disabled={busy} onClick={onGoogle} className="w-full py-3 rounded-2xl bg-white text-slate-900 font-bold text-sm flex items-center justify-center gap-2 active:scale-95">
                  <span className="font-black text-blue-600">G</span><span>{t.auth.googleBtn}</span>
                </button>
                <button onClick={() => setIsReg(!isReg)} className="w-full text-center text-xs text-purple-200 underline">
                  {isReg ? t.auth.haveAccount : t.auth.noAccount}
                </button>
              </>
            ) : (
              <div className="text-center text-xs text-amber-200/90 bg-amber-500/10 border border-amber-400/30 rounded-2xl p-3">
                Firebase pa ko konfigire nan <code>firebaseConfig</code>. Ou ka teste tout aplikasyon an nan Mòd Demo kounye a :
              </div>
            )}

            <div className="pt-2 border-t border-purple-500/20 space-y-2">
              <button onClick={() => loginDemo(false)} className="w-full py-3 rounded-2xl bg-cyan-500/20 border border-cyan-400/40 text-cyan-200 font-bold text-xs">
                🎮 {t.auth.demoBtn}
              </button>
              {!hasFb && (
                <button onClick={() => loginDemo(true)} className="w-full py-2.5 rounded-2xl bg-amber-500/20 border border-amber-400/40 text-amber-200 font-bold text-xs">
                  🛡️ Tester Dashboard Admin (Démo)
                </button>
              )}
            </div>
            <p className="text-[11px] text-purple-300/70 text-center">🔒 {t.auth.deviceWarning}</p>
          </div>
        </div>
      );
    }

    // ==================== PAGES UTILISATEUR ====================
    function PlayPage() {
      const { userDoc, patchUser, awardPoints, triggerLevel5ReferralIfAny, t, showToast } = useApp();
      const [muted, setMuted] = useState(sound.muted);
      const [result, setResult] = useState(null);
      const [doubled, setDoubled] = useState(false);
      const [adMode, setAdMode] = useState(null);
      const [dailyOpen, setDailyOpen] = useState(false);
      const [wheelOpen, setWheelOpen] = useState(false);
      const [countdown, setCountdown] = useState('');
      const [gameKey, setGameKey] = useState(0);
      const poppedRef = useRef(0);

      useEffect(() => {
        const iv = setInterval(() => {
          if (!userDoc || (userDoc.lives ?? 5) >= 5) { setCountdown(''); return; }
          const rem = Math.max(0, (userDoc.lastLifeRegenAt || Date.now()) + LIFE_REGEN_MS - Date.now());
          setCountdown(`${Math.floor(rem / 60000)}:${String(Math.floor((rem % 60000) / 1000)).padStart(2, '0')}`);
        }, 1000);
        return () => clearInterval(iv);
      }, [userDoc]);

      if (!userDoc) return null;
      const isVip = (userDoc.vipUntil || 0) > Date.now();
      const lives = userDoc.lives ?? 5;
      const level = userDoc.level || 1;

      const handleUseBooster = async (kind) => {
        const inv = { ...(userDoc.inventory || { bomb: 0, rainbow: 0, laser: 0 }) };
        if ((inv[kind] || 0) <= 0) return false;
        inv[kind] -= 1;
        await patchUser({ inventory: inv });
        return true;
      };

      const handleLevelEnd = async ({ won, score, stars }) => {
        const poppedNow = poppedRef.current; poppedRef.current = 0;
        const today = getHaitiDateKey();
        const curM = userDoc.missions || { date: today, levelsPlayed: 0, bubblesPopped: 0, adsWatched: 0, claimed: {} };
        const mPatch = { ...curM, levelsPlayed: (curM.levelsPlayed || 0) + 1, bubblesPopped: (curM.bubblesPopped || 0) + poppedNow };

        if (won) {
          const base = Math.min(350, 40 + stars * 30 + Math.floor(score / 40));
          const granted = await awardPoints(base, `Nivo ${level} (${stars}★)`);
          const nextLvl = level + 1;
          await patchUser({ level: nextLvl, gamesPlayed: (userDoc.gamesPlayed || 0) + 1, totalPopped: (userDoc.totalPopped || 0) + poppedNow, missions: mPatch });
          await triggerLevel5ReferralIfAny(nextLvl);
          setDoubled(false);
          setResult({ won: true, stars, score, points: granted, basePoints: base });
        } else {
          const nxtLives = Math.max(0, lives - 1);
          await patchUser({ lives: nxtLives, lastLifeRegenAt: lives === 5 ? Date.now() : userDoc.lastLifeRegenAt || Date.now(), gamesPlayed: (userDoc.gamesPlayed || 0) + 1, totalPopped: (userDoc.totalPopped || 0) + poppedNow, missions: mPatch });
          setResult({ won: false, stars: 0, score, points: 0, basePoints: 0 });
        }
      };

      return (
        <div className="px-3 pt-2 pb-24 max-w-md mx-auto space-y-2.5">
          <div className="flex items-center justify-between gap-2">
            <div className="flex items-center gap-2">
              <div className="px-3 py-1.5 rounded-2xl neon-card flex items-center gap-1.5">
                <Icons.Heart filled className="w-4 h-4 text-rose-500" />
                <span className="font-black text-sm">{lives}</span>
                {countdown && <span className="text-[10px] text-purple-200/75">{countdown}</span>}
              </div>
              <div className="px-3 py-1.5 rounded-2xl neon-card font-extrabold text-xs text-cyan-300">{t.play.level} {level}</div>
              {isVip && <div className="px-2 py-1 rounded-xl bg-amber-500/20 border border-amber-400/50 text-[10px] font-black text-amber-300">👑 x2</div>}
            </div>
            <div className="flex items-center gap-1.5">
              <button onClick={() => setDailyOpen(true)} className="p-2 rounded-xl bg-amber-500/20 border border-amber-400/40 text-amber-300 active:scale-95"><Icons.Gift className="w-4 h-4" /></button>
              <button onClick={() => setWheelOpen(true)} className="p-2 rounded-xl bg-fuchsia-500/20 border border-fuchsia-400/40 text-fuchsia-300 active:scale-95"><Icons.Sparkles className="w-4 h-4" /></button>
              <button onClick={() => { const n = !muted; setMuted(n); sound.setMuted(n); }} className="p-2 rounded-xl neon-card text-purple-200 active:scale-95">
                {muted ? <Icons.VolumeOff className="w-4 h-4 text-rose-400" /> : <Icons.VolumeOn className="w-4 h-4" />}
              </button>
            </div>
          </div>

          {lives <= 0 ? (
            <div className="neon-card rounded-3xl p-6 text-center space-y-4 my-6">
              <Icons.Heart filled className="w-14 h-14 text-rose-500 mx-auto animate-bounce" />
              <h2 className="text-xl font-black">{t.play.noLives}</h2>
              <p className="text-sm text-purple-200/80">{t.play.noLivesDesc}</p>
              {countdown && <div className="text-xs font-bold text-cyan-300">{t.play.nextLife}: {countdown}</div>}
              <button onClick={() => setAdMode('life')} className="neon-btn w-full py-3.5 rounded-2xl font-bold flex items-center justify-center gap-2">
                <Icons.Tv className="w-5 h-5" /><span>{t.play.watchAdLife}</span>
              </button>
            </div>
          ) : (
            <BubbleCanvas
              key={`${level}-${gameKey}`}
              level={level}
              disabled={Boolean(result)}
              inventory={userDoc.inventory}
              onUseBooster={handleUseBooster}
              onBubblePopped={c => { poppedRef.current += c; }}
              onLevelEnd={handleLevelEnd}
            />
          )}

          <p className="text-center text-[11px] text-purple-300/60">{t.play.tapToAim}</p>

          {result && (
            <div className="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
              <div className="neon-card w-full max-w-sm rounded-3xl p-6 text-center space-y-4">
                <h2 className={`text-2xl font-black ${result.won ? 'text-amber-300' : 'text-rose-400'}`}>{result.won ? t.play.winTitle : t.play.loseTitle}</h2>
                {result.won && (
                  <>
                    <div className="flex justify-center gap-2">
                      {[1, 2, 3].map(s => <Icons.Star key={s} filled={s <= result.stars} className={`w-9 h-9 ${s <= result.stars ? 'text-amber-400' : 'text-purple-800'}`} />)}
                    </div>
                    <div className="bg-black/35 rounded-2xl p-3 border border-purple-500/30">
                      <div className="text-xs text-purple-200">{t.play.pointsEarned}</div>
                      <div className="text-2xl font-black text-emerald-400">+{doubled ? result.points * 2 : result.points} pts</div>
                    </div>
                    {!doubled && result.points > 0 && (
                      <button onClick={() => setAdMode('double')} className="gold-btn w-full py-3 rounded-2xl font-bold text-slate-950 flex items-center justify-center gap-2 text-sm">
                        <Icons.Tv className="w-4 h-4" /><span>{t.play.doublePointsAd}</span>
                      </button>
                    )}
                  </>
                )}
                <button onClick={() => { setResult(null); setGameKey(k => k + 1); }} className="neon-btn w-full py-3.5 rounded-2xl font-bold text-base">
                  {result.won ? t.play.nextLevel : t.play.retry}
                </button>
              </div>
            </div>
          )}

          <DailyModal open={dailyOpen} onClose={() => setDailyOpen(false)} />
          <LuckyWheelModal open={wheelOpen} onClose={() => setWheelOpen(false)} />
          <AdSlot
            open={Boolean(adMode)}
            onClose={() => setAdMode(null)}
            rewardLabel={adMode === 'life' ? '+1 Lavi' : 'x2 Pwen Nivo'}
            onReward={async () => {
              if (adMode === 'life') { await patchUser({ lives: Math.min(5, (userDoc.lives || 0) + 1) }); showToast('+1 Lavi!', 'success'); }
              else if (adMode === 'double' && result) { await awardPoints(result.basePoints, 'Pub x2 Nivo'); setDoubled(true); showToast(t.play.doubled, 'success'); }
            }}
          />
        </div>
      );
    }

    function MissionsPage() {
      const { userDoc, appConfig, patchUser, awardPoints, pendingReferrals, claimPendingReferrals, t, showToast } = useApp();
      const [dailyOpen, setDailyOpen] = useState(false);
      const [wheelOpen, setWheelOpen] = useState(false);
      const [copied, setCopied] = useState(false);
      if (!userDoc) return null;

      const m = userDoc.missions || { levelsPlayed: 0, bubblesPopped: 0, adsWatched: 0, claimed: {} };
      const rw = appConfig.missionRewards || { play3: 150, pop100: 200, watch3: 250 };
      const list = [
        { key: 'play3', title: t.missions.m1Title, prog: m.levelsPlayed || 0, tgt: 3, reward: rw.play3 },
        { key: 'pop100', title: t.missions.m2Title, prog: m.bubblesPopped || 0, tgt: 100, reward: rw.pop100 },
        { key: 'watch3', title: t.missions.m3Title, prog: m.adsWatched || 0, tgt: 3, reward: rw.watch3 }
      ];

      const claim = async (item) => {
        if (m.claimed?.[item.key] || item.prog < item.tgt) return;
        const g = await awardPoints(item.reward, `Misyon ${item.key}`);
        await patchUser({ missions: { ...m, claimed: { ...(m.claimed || {}), [item.key]: true } } });
        showToast(`+${g} pts !`, 'success');
      };

      return (
        <div className="px-4 pt-4 pb-24 max-w-md mx-auto space-y-4">
          <div>
            <h1 className="text-xl font-black">{t.missions.title}</h1>
            <p className="text-xs text-purple-200/70">{t.missions.resetInfo}</p>
          </div>
          <div className="grid grid-cols-2 gap-3">
            <button onClick={() => setDailyOpen(true)} className="neon-card rounded-3xl p-4 text-left space-y-2 active:scale-95">
              <div className="w-10 h-10 rounded-2xl bg-amber-500/20 flex items-center justify-center"><Icons.Gift className="w-5 h-5 text-amber-300" /></div>
              <div className="font-bold text-sm">{t.play.dailyChest}</div>
              <div className="text-[11px] text-amber-300 font-semibold">{t.missions.streak}: {userDoc.streak || 0} j</div>
            </button>
            <button onClick={() => setWheelOpen(true)} className="neon-card rounded-3xl p-4 text-left space-y-2 active:scale-95">
              <div className="w-10 h-10 rounded-2xl bg-fuchsia-500/20 flex items-center justify-center"><Icons.Sparkles className="w-5 h-5 text-fuchsia-300" /></div>
              <div className="font-bold text-sm">{t.play.luckyWheel}</div>
              <div className="text-[11px] text-cyan-300 font-semibold">{t.missions.freeSpin}</div>
            </button>
          </div>

          <div className="neon-card rounded-3xl p-4 space-y-3">
            <div className="flex items-center gap-2 font-bold text-sm text-cyan-300"><Icons.Target className="w-4 h-4" /><span>{t.missions.dailyMissions}</span></div>
            {list.map(it => {
              const done = Boolean(m.claimed?.[it.key]);
              const ready = !done && it.prog >= it.tgt;
              const pct = Math.min(100, Math.round((it.prog / it.tgt) * 100));
              return (
                <div key={it.key} className="bg-black/30 rounded-2xl p-3 border border-purple-500/20">
                  <div className="flex justify-between items-center mb-1.5">
                    <span className="font-bold text-sm">{it.title}</span>
                    <span className="text-xs font-black text-amber-300">+{it.reward} pts</span>
                  </div>
                  <div className="w-full h-2 rounded-full bg-purple-950 overflow-hidden mb-2">
                    <div className="h-full bg-gradient-to-r from-fuchsia-500 to-cyan-400" style={{ width: `${pct}%` }} />
                  </div>
                  <div className="flex justify-between items-center">
                    <span className="text-xs text-purple-200/75">{Math.min(it.prog, it.tgt)} / {it.tgt}</span>
                    {done ? <span className="text-xs font-bold text-emerald-400">✓ {t.missions.claimed}</span> : (
                      <button disabled={!ready} onClick={() => claim(it)} className="px-3.5 py-1.5 rounded-xl neon-btn text-xs font-bold">
                        {ready ? t.missions.claim : t.missions.inProgress}
                      </button>
                    )}
                  </div>
                </div>
              );
            })}
          </div>

          <div className="neon-card rounded-3xl p-4 space-y-3">
            <div className="font-bold text-sm text-fuchsia-300">👥 {t.missions.referralTitle}</div>
            <p className="text-xs text-purple-200/80">{t.missions.referralDesc}</p>
            <div className="flex items-center justify-between bg-black/40 border border-purple-500/30 rounded-2xl px-3 py-2.5">
              <div>
                <div className="text-[10px] text-purple-300">{t.missions.yourCode}</div>
                <div className="font-black text-base tracking-wider text-amber-300">{userDoc.referralCode}</div>
              </div>
              <button onClick={() => { navigator.clipboard?.writeText(userDoc.referralCode || ''); setCopied(true); setTimeout(() => setCopied(false), 1800); }} className="px-3 py-2 rounded-xl bg-purple-600/40 border border-purple-400/40 text-xs font-bold flex items-center gap-1.5">
                <Icons.Copy className="w-3.5 h-3.5" /><span>{copied ? t.missions.copied : t.missions.copy}</span>
              </button>
            </div>
            {pendingReferrals.length > 0 && (
              <button onClick={async () => { const g = await claimPendingReferrals(); if (g > 0) showToast(`+${g} pts !`, 'success'); }} className="gold-btn w-full py-3 rounded-2xl font-bold text-sm text-slate-950">
                🎁 {t.missions.claimReferral} ({pendingReferrals.length})
              </button>
            )}
          </div>
          <DailyModal open={dailyOpen} onClose={() => setDailyOpen(false)} />
          <LuckyWheelModal open={wheelOpen} onClose={() => setWheelOpen(false)} />
        </div>
      );
    }

    function ShopPage() {
      const { userDoc, appConfig, orders, purchaseShopItem, t, showToast } = useApp();
      const [mcItem, setMcItem] = useState(null);
      const [phone, setPhone] = useState('');
      const [txId, setTxId] = useState('');
      const [busy, setBusy] = useState(false);
      if (!userDoc) return null;
      const items = (appConfig.shopItems || []).filter(i => i.active);

      const buyPts = async (it) => {
        setBusy(true);
        try { await purchaseShopItem(it, 'points'); showToast(t.shop.boughtSuccess, 'success'); }
        catch (e) { showToast(e.message, 'error'); }
        finally { setBusy(false); }
      };
      const buyMc = async (e) => {
        e.preventDefault();
        const cp = phone.replace(/\D/g, '');
        if (cp.length !== 8 || !txId.trim()) { showToast('Nimewo 8 chif ak ID tranzaksyon obligatwa', 'error'); return; }
        setBusy(true);
        try {
          await purchaseShopItem(mcItem, 'moncash', { phone: cp, txId });
          showToast(t.shop.orderSent, 'success');
          setMcItem(null); setPhone(''); setTxId('');
        } catch (ex) { showToast(ex.message, 'error'); }
        finally { setBusy(false); }
      };

      return (
        <div className="px-4 pt-4 pb-24 max-w-md mx-auto space-y-4">
          <div className="flex items-center justify-between">
            <div>
              <h1 className="text-xl font-black flex items-center gap-2"><Icons.Bag className="w-5 h-5 text-fuchsia-400" />{t.shop.title}</h1>
              <p className="text-xs text-purple-200/70">{t.shop.subtitle}</p>
            </div>
            <div className="px-3 py-1.5 rounded-2xl neon-card text-xs font-black text-amber-300">{userDoc.points} pts</div>
          </div>

          <div className="space-y-3">
            {items.map(it => {
              const out = it.stock <= 0;
              return (
                <div key={it.id} className="neon-card rounded-3xl p-4 space-y-3">
                  <div className="flex justify-between items-start">
                    <div>
                      <div className="font-extrabold text-base">{t.shop.items[it.id] || it.id}</div>
                      <div className="text-[11px] text-purple-200/70">{out ? t.shop.outOfStock : `${t.shop.inStock}: ${it.stock}`}</div>
                    </div>
                    <span className="px-2.5 py-1 rounded-xl bg-amber-500/15 border border-amber-400/35 text-xs font-black text-amber-300">{it.htgPrice} HTG</span>
                  </div>
                  <div className="grid grid-cols-2 gap-2">
                    <button disabled={out || busy || userDoc.points < it.pointsPrice} onClick={() => buyPts(it)} className="py-2.5 px-3 rounded-2xl bg-purple-600/35 border border-purple-400/40 text-xs font-bold disabled:opacity-40 active:scale-95">
                      🪙 {it.pointsPrice} pts
                    </button>
                    <button disabled={out || busy} onClick={() => setMcItem(it)} className="py-2.5 px-3 rounded-2xl neon-btn text-xs font-bold">
                      📱 MonCash ({it.htgPrice} G)
                    </button>
                  </div>
                </div>
              );
            })}
          </div>

          {orders.length > 0 && (
            <div className="neon-card rounded-3xl p-4 space-y-2">
              <h3 className="font-bold text-sm text-cyan-300">{t.shop.myOrders}</h3>
              {orders.map(o => (
                <div key={o.id} className="flex justify-between items-center text-xs bg-black/30 rounded-2xl p-2.5 border border-purple-500/20">
                  <div>
                    <div className="font-bold">{t.shop.items[o.itemId] || o.itemId}</div>
                    <div className="text-[10px] text-purple-300/70">TX: {o.moncashTxId} • {formatShortDate(o.createdAt)}</div>
                  </div>
                  <span className={`px-2 py-0.5 rounded-full font-bold text-[10px] ${o.status === 'delivered' ? 'bg-emerald-500/20 text-emerald-300' : o.status === 'rejected' ? 'bg-rose-500/20 text-rose-300' : 'bg-amber-500/20 text-amber-300'}`}>
                    {t.wallet.status[o.status] || o.status}
                  </span>
                </div>
              ))}
            </div>
          )}

          {mcItem && (
            <div className="fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-4">
              <form onSubmit={buyMc} className="neon-card w-full max-w-sm rounded-3xl p-5 space-y-3 relative">
                <button type="button" onClick={() => setMcItem(null)} className="absolute top-4 right-4 p-1.5 rounded-full bg-white/10"><Icons.X className="w-4 h-4" /></button>
                <h3 className="font-black text-lg text-fuchsia-300">{t.shop.moncashTitle}</h3>
                <div className="text-xs font-bold">{t.shop.items[mcItem.id]} — <span className="text-amber-300">{mcItem.htgPrice} HTG</span></div>
                <div className="bg-black/40 border border-amber-400/40 rounded-2xl p-3 text-xs space-y-1">
                  <p className="text-purple-200">{t.shop.moncashStep1}</p>
                  <p className="text-xl font-black text-amber-300 tracking-wider">📱 {appConfig.moncashNumber || '49260222'}</p>
                </div>
                <p className="text-xs text-purple-200">{t.shop.moncashStep2}</p>
                <input type="tel" placeholder={t.shop.yourPhone} value={phone} onChange={e => setPhone(e.target.value)} className="w-full px-4 py-3 rounded-2xl bg-black/40 border border-purple-500/30 text-sm" />
                <input type="text" placeholder={t.shop.txId} value={txId} onChange={e => setTxId(e.target.value)} className="w-full px-4 py-3 rounded-2xl bg-black/40 border border-purple-500/30 text-sm" />
                <button disabled={busy} type="submit" className="neon-btn w-full py-3.5 rounded-2xl font-bold">{t.shop.submitOrder}</button>
              </form>
            </div>
          )}
        </div>
      );
    }

    function WalletPage() {
      const { userDoc, appConfig, getEffectiveDailyCap, transactions, withdrawals, convertPointsToHtg, requestWithdrawal, t, showToast } = useApp();
      const [ptsIn, setPtsIn] = useState('2000');
      const [phone, setPhone] = useState('');
      const [wdAmt, setWdAmt] = useState('100');
      const [busy, setBusy] = useState(false);
      if (!userDoc) return null;

      const rate = appConfig.pointsPerHtg || 2000;
      const minWd = appConfig.minWithdrawalHtg || 100;
      const cap = getEffectiveDailyCap();
      const daysOld = getDaysOld(userDoc.createdAt);
      const withdrewToday = userDoc.lastWithdrawalDate === getHaitiDateKey();

      const onConvert = async () => {
        const val = Math.floor(Number(ptsIn) || 0);
        if (val < rate || val > userDoc.points) { showToast(`Min: ${rate} pts`, 'error'); return; }
        setBusy(true);
        const ok = await convertPointsToHtg(val);
        if (ok) showToast(`+${(val / rate).toFixed(2)} HTG !`, 'success');
        setBusy(false);
      };

      const onWithdraw = async (e) => {
        e.preventDefault(); setBusy(true);
        try { await requestWithdrawal(phone, Number(wdAmt)); showToast('Demann retrè voye!', 'success'); setPhone(''); }
        catch (ex) { showToast(ex.message, 'error'); }
        finally { setBusy(false); }
      };

      return (
        <div className="px-4 pt-4 pb-24 max-w-md mx-auto space-y-4">
          <h1 className="text-xl font-black flex items-center gap-2"><Icons.Wallet className="w-5 h-5 text-amber-300" />{t.wallet.title}</h1>
          <div className="grid grid-cols-2 gap-3">
            <div className="neon-card rounded-3xl p-4">
              <div className="text-xs text-purple-200/75">{t.wallet.pointsBal}</div>
              <div className="text-2xl font-black text-amber-300 mt-1">{userDoc.points || 0}</div>
              <div className="text-[10px] text-cyan-300 mt-1">{t.wallet.dailyProgress}: {userDoc.dailyPointsEarned || 0}/{cap}</div>
            </div>
            <div className="neon-card rounded-3xl p-4">
              <div className="text-xs text-purple-200/75">{t.wallet.htgBal}</div>
              <div className="text-2xl font-black text-emerald-400 mt-1">{(userDoc.htgBalance || 0).toFixed(2)} G</div>
              <div className="text-[10px] text-purple-200/70 mt-1">{rate} pts = 1 HTG</div>
            </div>
          </div>

          <div className="neon-card rounded-3xl p-4 space-y-3">
            <div className="font-bold text-sm text-cyan-300">🔄 {t.wallet.convertTitle}</div>
            <div className="flex gap-2">
              <input type="number" value={ptsIn} onChange={e => setPtsIn(e.target.value)} className="flex-1 px-3.5 py-2.5 rounded-2xl bg-black/40 border border-purple-500/30 text-sm font-bold" />
              <button onClick={() => setPtsIn(String(userDoc.points || 0))} className="px-3 rounded-2xl bg-purple-600/30 border border-purple-400/40 text-xs font-bold">MAX</button>
            </div>
            <div className="text-xs text-purple-200">{t.wallet.willReceive}: <b className="text-emerald-400">{(Math.max(0, Number(ptsIn) || 0) / rate).toFixed(2)} HTG</b></div>
            <button disabled={busy || (userDoc.points || 0) < rate} onClick={onConvert} className="neon-btn w-full py-3 rounded-2xl font-bold text-sm">{t.wallet.convertBtn}</button>
          </div>

          <form onSubmit={onWithdraw} className="neon-card rounded-3xl p-4 space-y-3">
            <div className="flex items-center justify-between">
              <span className="font-bold text-sm text-fuchsia-300">💸 {t.wallet.withdrawTitle}</span>
              <span className="text-[11px] font-bold text-amber-300">Min: {minWd} HTG</span>
            </div>
            <input type="tel" placeholder={t.wallet.moncashPhone} value={phone} onChange={e => setPhone(e.target.value)} className="w-full px-3.5 py-2.5 rounded-2xl bg-black/40 border border-purple-500/30 text-sm" />
            <input type="number" placeholder={t.wallet.amountHtg} value={wdAmt} onChange={e => setWdAmt(e.target.value)} className="w-full px-3.5 py-2.5 rounded-2xl bg-black/40 border border-purple-500/30 text-sm" />
            <div className="text-[11px] text-purple-200/75 space-y-0.5">
              <p className={daysOld < 3 ? 'text-amber-300' : 'text-emerald-300'}>• {t.wallet.ruleAge} ({daysOld}/3 j)</p>
              <p>• {t.wallet.ruleDaily}</p>
            </div>
            <button disabled={busy || daysOld < 3 || withdrewToday || (userDoc.htgBalance || 0) < minWd} type="submit" className="gold-btn w-full py-3 rounded-2xl font-bold text-sm text-slate-950">{t.wallet.withdrawBtn}</button>
          </form>

          <div className="neon-card rounded-3xl p-4 space-y-2.5">
            <div className="font-bold text-sm text-purple-200">📜 {t.wallet.history}</div>
            {withdrawals.map(w => (
              <div key={w.id} className="bg-black/35 rounded-2xl p-3 border border-purple-500/25 flex justify-between items-center text-xs">
                <div>
                  <div className="font-bold">MonCash {w.phone} — {w.amountHtg} HTG</div>
                  <div className="text-[10px] text-purple-300/70">{formatShortDate(w.createdAt)}</div>
                  {w.reason && <div className="text-[10px] text-rose-300">{t.wallet.reason}: {w.reason}</div>}
                </div>
                <span className={`px-2.5 py-1 rounded-full font-bold text-[10px] ${w.status === 'paid' ? 'bg-emerald-500/20 text-emerald-300' : w.status === 'rejected' ? 'bg-rose-500/20 text-rose-300' : 'bg-amber-500/20 text-amber-300'}`}>
                  {t.wallet.status[w.status] || w.status}
                </span>
              </div>
            ))}
            {transactions.slice(0, 12).map(tx => (
              <div key={tx.id} className="flex justify-between items-center text-xs py-1.5 border-b border-purple-500/15 last:border-0">
                <div><div className="font-semibold">{tx.details}</div><div className="text-[10px] text-purple-300/60">{formatShortDate(tx.createdAt)}</div></div>
                <span className="font-black text-cyan-300">{tx.amountLabel}</span>
              </div>
            ))}
          </div>
        </div>
      );
    }

    function ProfilePage({ onOpenAdmin }) {
      const { userDoc, isAdmin, lang, toggleLang, logout, t } = useApp();
      if (!userDoc) return null;
      const isVip = (userDoc.vipUntil || 0) > Date.now();
      const noAds = (userDoc.noAdsUntil || 0) > Date.now();
      const inv = userDoc.inventory || { bomb: 0, rainbow: 0, laser: 0 };

      return (
        <div className="px-4 pt-4 pb-24 max-w-md mx-auto space-y-4">
          <div className="neon-card rounded-3xl p-5 flex items-center gap-4">
            <div className="w-14 h-14 rounded-2xl bg-gradient-to-br from-fuchsia-500 to-purple-700 flex items-center justify-center"><Icons.User className="w-7 h-7" /></div>
            <div className="flex-1 min-w-0">
              <h2 className="text-lg font-black truncate">{userDoc.pseudo}</h2>
              <p className="text-xs text-purple-200/75 truncate">{userDoc.email}</p>
              <p className="text-[10px] text-cyan-300 mt-0.5">{t.profile.memberSince}: {formatShortDate(userDoc.createdAt)}</p>
            </div>
          </div>

          {(isVip || noAds) && (
            <div className="flex gap-2">
              {isVip && <div className="flex-1 rounded-2xl bg-amber-500/15 border border-amber-400/40 p-3 text-xs font-bold text-amber-300">👑 {t.profile.vipActive}</div>}
              {noAds && <div className="flex-1 rounded-2xl bg-emerald-500/15 border border-emerald-400/40 p-3 text-xs font-bold text-emerald-300">📺 {t.profile.noAdsActive}</div>}
            </div>
          )}

          <div className="neon-card rounded-3xl p-4 space-y-3">
            <h3 className="font-bold text-sm text-cyan-300">{t.profile.stats}</h3>
            <div className="grid grid-cols-3 gap-2 text-center">
              <div className="bg-black/35 rounded-2xl p-2.5"><div className="text-lg font-black text-amber-300">{userDoc.level || 1}</div><div className="text-[10px] text-purple-200/75">{t.play.level}</div></div>
              <div className="bg-black/35 rounded-2xl p-2.5"><div className="text-lg font-black text-fuchsia-300">{userDoc.totalPopped || 0}</div><div className="text-[10px] text-purple-200/75">{t.profile.totalPopped}</div></div>
              <div className="bg-black/35 rounded-2xl p-2.5"><div className="text-lg font-black text-emerald-300">{userDoc.gamesPlayed || 0}</div><div className="text-[10px] text-purple-200/75">{t.profile.gamesPlayed}</div></div>
            </div>
          </div>

          <div className="neon-card rounded-3xl p-4 space-y-3">
            <h3 className="font-bold text-sm text-fuchsia-300">{t.profile.inventory}</h3>
            <div className="grid grid-cols-3 gap-2 text-center">
              <div className="bg-black/35 rounded-2xl p-3"><div className="text-lg">💣</div><div className="font-black">{inv.bomb || 0}</div><div className="text-[10px] text-purple-200/70">{t.play.bomb}</div></div>
              <div className="bg-black/35 rounded-2xl p-3"><div className="text-lg">🌈</div><div className="font-black">{inv.rainbow || 0}</div><div className="text-[10px] text-purple-200/70">{t.play.rainbow}</div></div>
              <div className="bg-black/35 rounded-2xl p-3"><div className="text-lg">🎯</div><div className="font-black">{inv.laser || 0}</div><div className="text-[10px] text-purple-200/70">{t.play.laser}</div></div>
            </div>
          </div>

          <div className="space-y-2.5">
            <button onClick={toggleLang} className="w-full py-3.5 px-4 rounded-2xl neon-card flex items-center justify-between font-bold text-sm">
              <span className="flex items-center gap-2"><Icons.Globe className="w-4 h-4 text-cyan-300" />{t.profile.language}</span>
              <span className="text-amber-300">{lang === 'ht' ? 'Kreyòl ayisyen 🇭🇹' : 'Français 🇫🇷'}</span>
            </button>
            {isAdmin && (
              <button onClick={onOpenAdmin} className="w-full py-3.5 px-4 rounded-2xl bg-amber-500/20 border border-amber-400/50 text-amber-300 font-black text-sm flex items-center justify-center gap-2">
                <Icons.Shield className="w-4 h-4" />{t.profile.adminPortal}
              </button>
            )}
            <button onClick={logout} className="w-full py-3.5 px-4 rounded-2xl bg-rose-500/15 border border-rose-500/35 text-rose-300 font-bold text-sm">
              🚪 {t.profile.logout}
            </button>
          </div>
        </div>
      );
    }

    // ==================== DASHBOARD ADMIN (pierreancyto5@gmail.com) ====================
    function AdminPage({ onExit }) {
      const { fb, isAdmin, demoMode, appConfig, setAppConfig, setTodayGlobalStats, t, showToast } = useApp();
      const [sub, setSub] = useState('overview');
      const [usersList, setUsersList] = useState([]);
      const [wdList, setWdList] = useState([]);
      const [ordList, setOrdList] = useState([]);
      const [statsList, setStatsList] = useState([]);
      const [fraudList, setFraudList] = useState([]);
      const [logsList, setLogsList] = useState([]);
      const [search, setSearch] = useState('');
      const [wdFilter, setWdFilter] = useState('all');
      const [cfgForm, setCfgForm] = useState(appConfig);
      const [rejModal, setRejModal] = useState(null);
      const [rejReason, setRejReason] = useState('');

      useEffect(() => { setCfgForm(appConfig); }, [appConfig]);

      const loadData = useCallback(async () => {
        if (!isAdmin) return;
        if (demoMode || !fb?.configured) {
          const ds = buildDemoAdminDataset();
          setUsersList(ds.users); setWdList(ds.withdrawals); setOrdList(ds.orders);
          setStatsList(ds.dailyStats); setFraudList(ds.fraudAlerts); setLogsList(ds.adminLogs);
          setTodayGlobalStats(ds.dailyStats[ds.dailyStats.length - 1]);
          return;
        }
        try {
          const [uS, wS, oS, sS, fS, lS] = await Promise.all([
            fb.getDocs(fb.query(fb.collection(fb.db, 'users'), fb.limit(100))),
            fb.getDocs(fb.query(fb.collection(fb.db, 'withdrawals'), fb.orderBy('createdAt', 'desc'), fb.limit(100))),
            fb.getDocs(fb.query(fb.collection(fb.db, 'shop_orders'), fb.orderBy('createdAt', 'desc'), fb.limit(100))),
            fb.getDocs(fb.query(fb.collection(fb.db, 'stats_daily'), fb.orderBy('date', 'desc'), fb.limit(30))),
            fb.getDocs(fb.query(fb.collection(fb.db, 'fraud_alerts'), fb.orderBy('createdAt', 'desc'), fb.limit(50))),
            fb.getDocs(fb.query(fb.collection(fb.db, 'admin_logs'), fb.orderBy('createdAt', 'desc'), fb.limit(50)))
          ]);
          setUsersList(uS.docs.map(d => ({ id: d.id, ...d.data() })));
          setWdList(wS.docs.map(d => ({ id: d.id, ...d.data() })));
          setOrdList(oS.docs.map(d => ({ id: d.id, ...d.data() })));
          const stArr = sS.docs.map(d => ({ id: d.id, ...d.data() })).reverse();
          setStatsList(stArr);
          setTodayGlobalStats(stArr.find(x => x.date === getHaitiDateKey()) || null);
          setFraudList(fS.docs.map(d => ({ id: d.id, ...d.data() })));
          setLogsList(lS.docs.map(d => ({ id: d.id, ...d.data() })));
        } catch (e) { showToast(e.message, 'error'); }
      }, [isAdmin, demoMode, fb, setTodayGlobalStats, showToast]);

      useEffect(() => { loadData(); }, [loadData]);

      if (!isAdmin) {
        return (
          <div className="min-h-screen flex flex-col items-center justify-center p-6 text-center space-y-4">
            <Icons.Shield className="w-16 h-16 text-rose-500" />
            <h1 className="text-xl font-black text-rose-400">Accès Refusé (403)</h1>
            <p className="text-xs text-purple-200/75">Réservé uniquement à {ADMIN_EMAIL}.</p>
            <button onClick={onExit} className="neon-btn px-6 py-3 rounded-2xl font-bold text-sm">Retour</button>
          </div>
        );
      }

      const writeLog = async (action, details) => {
        const entry = { adminEmail: ADMIN_EMAIL, action, details, createdAt: (demoMode || !fb?.configured) ? Date.now() : fb.serverTimestamp() };
        setLogsList(p => [{ id: 'l_' + Date.now(), ...entry }, ...p]);
        if (!demoMode && fb?.configured) await fb.addDoc(fb.collection(fb.db, 'admin_logs'), entry).catch(() => {});
      };

      const todayKey = getHaitiDateKey();
      const todayStat = statsList.find(s => s.date === todayKey) || statsList[statsList.length - 1] || {};
      const revPerAd = cfgForm.estRevenuePerAdHtg || 0.45;
      const sumS = (arr) => arr.reduce((a, s) => {
        const r = (s.adViews || 0) * revPerAd, h = s.htgDistributed || 0;
        return { rev: a.rev + r, htg: a.htg + h, pts: a.pts + (s.pointsDistributed || 0), profit: a.profit + (r - h) };
      }, { rev: 0, htg: 0, pts: 0, profit: 0 });
      const dayT = sumS([todayStat]), weekT = sumS(statsList.slice(-7)), monthT = sumS(statsList.slice(-30));
      const ratio = dayT.rev > 0 ? (dayT.htg / dayT.rev) * 100 : 0;
      const alertOn = dayT.rev > 0 && ratio > (cfgForm.maxPayoutPercent || 60);

      const toggleSuspend = async (u) => {
        const nxt = !u.isSuspended;
        setUsersList(p => p.map(x => x.uid === u.uid ? { ...x, isSuspended: nxt } : x));
        if (!demoMode && fb?.configured) await fb.updateDoc(fb.doc(fb.db, 'users', u.uid), { isSuspended: nxt });
        await writeLog(nxt ? 'SUSPEND' : 'ACTIVATE', `${u.pseudo} (${u.uid})`);
        showToast('Statut mis à jour', 'success');
      };

      const adjBal = async (u, field, delta) => {
        const reason = window.prompt('Justification obligatoire :');
        if (!reason) return;
        const val = Math.max(0, Number(((u[field] || 0) + delta).toFixed(2)));
        setUsersList(p => p.map(x => x.uid === u.uid ? { ...x, [field]: val } : x));
        if (!demoMode && fb?.configured) await fb.updateDoc(fb.doc(fb.db, 'users', u.uid), { [field]: val });
        await writeLog('ADJUST_BAL', `${u.pseudo} ${field} ${delta > 0 ? '+' : ''}${delta} (${reason})`);
        showToast('Solde ajusté', 'success');
      };

      const approveWd = async (w) => {
        setWdList(p => p.map(x => x.id === w.id ? { ...x, status: 'paid' } : x));
        if (!demoMode && fb?.configured) await fb.updateDoc(fb.doc(fb.db, 'withdrawals', w.id), { status: 'paid' });
        await writeLog('APPROVE_WD', `${w.amountHtg} HTG → ${w.phone} (${w.pseudo})`);
        showToast('Payé !', 'success');
      };

      const submitRejectWd = async () => {
        if (!rejModal) return;
        const w = rejModal;
        setWdList(p => p.map(x => x.id === w.id ? { ...x, status: 'rejected', reason: rejReason } : x));
        if (!demoMode && fb?.configured) {
          await fb.updateDoc(fb.doc(fb.db, 'withdrawals', w.id), { status: 'rejected', reason: rejReason });
          const u = usersList.find(x => x.uid === w.uid);
          if (u) await fb.updateDoc(fb.doc(fb.db, 'users', w.uid), { htgBalance: Number(((u.htgBalance || 0) + w.amountHtg).toFixed(2)) });
        }
        await writeLog('REJECT_WD', `${w.amountHtg} HTG (${w.pseudo}): ${rejReason}`);
        setRejModal(null); setRejReason(''); showToast('Refusé & remboursé', 'info');
      };

      const exportCsv = () => {
        const csv = [['ID,Pseudo,Tel,HTG,Statut,Date'], ...wdList.map(w => `${w.id},${w.pseudo},${w.phone},${w.amountHtg},${w.status},${formatShortDate(w.createdAt)}`)].join('\n');
        const a = document.createElement('a');
        a.href = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8;' }));
        a.download = `retraits_${todayKey}.csv`; a.click();
      };

      const approveOrder = async (o) => {
        setOrdList(p => p.map(x => x.id === o.id ? { ...x, status: 'delivered' } : x));
        if (!demoMode && fb?.configured) {
          await fb.updateDoc(fb.doc(fb.db, 'shop_orders', o.id), { status: 'delivered' });
          const u = usersList.find(x => x.uid === o.uid);
          if (u) {
            const inv = { ...(u.inventory || { bomb: 0, rainbow: 0, laser: 0 }) };
            const patch = {}, q = o.qty || 3;
            if (o.itemId === 'lives_5') patch.lives = Math.min(10, (u.lives || 0) + 5);
            if (o.itemId === 'bomb_3') patch.inventory = { ...inv, bomb: (inv.bomb || 0) + q };
            if (o.itemId === 'rainbow_3') patch.inventory = { ...inv, rainbow: (inv.rainbow || 0) + q };
            if (o.itemId === 'laser_3') patch.inventory = { ...inv, laser: (inv.laser || 0) + q };
            if (o.itemId === 'wheel_3') patch.wheelExtraSpins = (u.wheelExtraSpins || 0) + q;
            if (o.itemId === 'vip_7d') patch.vipUntil = Math.max(Date.now(), u.vipUntil || 0) + 7 * 86400000;
            if (o.itemId === 'noads_30d') patch.noAdsUntil = Math.max(Date.now(), u.noAdsUntil || 0) + 30 * 86400000;
            await fb.updateDoc(fb.doc(fb.db, 'users', o.uid), patch);
          }
        }
        await writeLog('DELIVER_ORDER', `${o.itemId} → ${o.pseudo}`);
        showToast('Livré !', 'success');
      };

      const saveSettings = async () => {
        setAppConfig(cfgForm);
        if (demoMode || !fb?.configured) localStorage.setItem('bb_demo_config', JSON.stringify(cfgForm));
        else await fb.setDoc(fb.doc(fb.db, 'config', 'app'), cfgForm, { merge: true });
        await writeLog('SAVE_SETTINGS', 'Paramètres mis à jour');
        showToast('Enregistré !', 'success');
      };

      const updateShopItemField = (idx, field, val) => {
        const next = cfgForm.shopItems.map((it, i) => i === idx ? { ...it, [field]: val } : it);
        setCfgForm({ ...cfgForm, shopItems: next });
      };

      const filteredU = usersList.filter(u => (u.pseudo || '').toLowerCase().includes(search.toLowerCase()) || (u.email || '').toLowerCase().includes(search.toLowerCase()));
      const filteredW = wdList.filter(w => wdFilter === 'all' ? true : w.status === wdFilter);

      return (
        <div className="px-3 pt-3 pb-16 max-w-2xl mx-auto space-y-4">
          <div className="flex items-center justify-between">
            <button onClick={onExit} className="px-3 py-2 rounded-xl neon-card text-xs font-bold flex items-center gap-1"><Icons.Back className="w-4 h-4" />Jeu</button>
            <h1 className="font-black text-base text-amber-300 flex items-center gap-1.5"><Icons.Shield className="w-4 h-4" />{t.admin.title}</h1>
            <button onClick={() => { const ds = buildDemoAdminDataset(); setUsersList(ds.users); setWdList(ds.withdrawals); setOrdList(ds.orders); setStatsList(ds.dailyStats); setFraudList(ds.fraudAlerts); setLogsList(ds.adminLogs); showToast('Données démo chargées', 'success'); }} className="px-2.5 py-2 rounded-xl bg-cyan-500/20 border border-cyan-400/40 text-[11px] font-bold text-cyan-200">Démo</button>
          </div>

          {alertOn && (
            <div className="rounded-2xl bg-rose-600/25 border-2 border-rose-500 p-3 text-xs font-bold text-rose-200 flex items-start gap-2 animate-pulse">
              <Icons.Alert className="w-5 h-5 text-rose-400 shrink-0" />
              <span>{t.admin.profitAlert} ({ratio.toFixed(0)}% &gt; {cfgForm.maxPayoutPercent}%)</span>
            </div>
          )}

          <div className="flex gap-1.5 overflow-x-auto no-scrollbar pb-1">
            {[['overview', t.admin.overview], ['users', t.admin.users], ['withdrawals', t.admin.withdrawals], ['orders', t.admin.orders], ['settings', t.admin.settings], ['logs', t.admin.logs]].map(([id, lbl]) => (
              <button key={id} onClick={() => setSub(id)} className={`px-3 py-2 rounded-xl text-xs font-bold shrink-0 ${sub === id ? 'neon-btn' : 'neon-card text-purple-200'}`}>{lbl}</button>
            ))}
          </div>

          {sub === 'overview' && (
            <div className="space-y-3">
              <div className="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                <div className="neon-card rounded-2xl p-3"><div className="text-[10px] text-purple-300">Utilisateurs</div><div className="text-xl font-black">{usersList.length}</div><div className="text-[10px] text-emerald-300">Actifs: {usersList.filter(u => u.lastActiveDate === todayKey).length}</div></div>
                <div className="neon-card rounded-2xl p-3"><div className="text-[10px] text-purple-300">Rev. Pubs (J)</div><div className="text-xl font-black text-cyan-300">{dayT.rev.toFixed(1)} G</div><div className="text-[10px] text-purple-200">{todayStat.adViews || 0} vues</div></div>
                <div className="neon-card rounded-2xl p-3"><div className="text-[10px] text-purple-300">HTG Sortis (J)</div><div className="text-xl font-black text-amber-300">{dayT.htg.toFixed(1)} G</div><div className="text-[10px] text-purple-200">{dayT.pts} pts</div></div>
                <div className="neon-card rounded-2xl p-3"><div className="text-[10px] text-purple-300">Profit (J/7j/30j)</div><div className={`text-lg font-black ${dayT.profit >= 0 ? 'text-emerald-400' : 'text-rose-400'}`}>{dayT.profit.toFixed(1)} G</div><div className="text-[10px] text-purple-200">{weekT.profit.toFixed(0)} | {monthT.profit.toFixed(0)}</div></div>
              </div>

              <div className="neon-card rounded-3xl p-4 space-y-2">
                <div className="text-xs font-bold text-cyan-300">Revenus Pubs (cyan) vs HTG Distribués (rose) - 7j</div>
                <div className="flex items-end gap-2 h-28 pt-3">
                  {statsList.slice(-7).map(s => {
                    const rev = (s.adViews || 0) * revPerAd, htg = s.htgDistributed || 0, maxV = Math.max(200, rev, htg);
                    return (
                      <div key={s.date} className="flex-1 flex flex-col items-center gap-1 h-full justify-end">
                        <div className="w-full flex gap-0.5 items-end justify-center h-20">
                          <div className="w-2.5 bg-cyan-400 rounded-t" style={{ height: `${Math.min(100, (rev / maxV) * 100)}%` }} />
                          <div className="w-2.5 bg-fuchsia-500 rounded-t" style={{ height: `${Math.min(100, (htg / maxV) * 100)}%` }} />
                        </div>
                        <span className="text-[9px] text-purple-300">{s.date.slice(5)}</span>
                      </div>
                    );
                  })}
                </div>
              </div>

              <div className="neon-card rounded-3xl p-4 space-y-2">
                <div className="text-xs font-bold text-rose-300">Signaux Anti-Triche ({fraudList.length})</div>
                {fraudList.map(f => (
                  <div key={f.id} className="bg-rose-500/10 border border-rose-500/30 rounded-xl p-2.5 text-xs">
                    <div className="font-bold">{f.pseudo} — {f.type}</div>
                    <div className="text-[11px] text-rose-200/80">{f.details}</div>
                  </div>
                ))}
              </div>
            </div>
          )}

          {sub === 'users' && (
            <div className="space-y-3">
              <input type="text" placeholder="Rechercher pseudo ou email..." value={search} onChange={e => setSearch(e.target.value)} className="w-full px-4 py-2.5 rounded-2xl neon-card text-sm" />
              {filteredU.map(u => (
                <div key={u.uid} className="neon-card rounded-2xl p-3 space-y-2 text-xs">
                  <div className="flex justify-between">
                    <div>
                      <div className="font-black text-sm">{u.pseudo} {u.isSuspended && <span className="text-rose-400">(SUSPENDU)</span>}</div>
                      <div className="text-[11px] text-purple-300/75">{u.email} • Niv {u.level}</div>
                      <div className="text-[10px] text-purple-300/60">Appareil: {u.deviceFingerprint}</div>
                    </div>
                    <div className="text-right"><div className="font-bold text-amber-300">{u.points} pts</div><div className="font-bold text-emerald-400">{u.htgBalance} HTG</div></div>
                  </div>
                  <div className="flex flex-wrap gap-1.5">
                    <button onClick={() => adjBal(u, 'points', 500)} className="px-2.5 py-1 rounded-lg bg-purple-600/40 font-bold">+500 pts</button>
                    <button onClick={() => adjBal(u, 'htgBalance', 50)} className="px-2.5 py-1 rounded-lg bg-emerald-600/40 font-bold">+50 HTG</button>
                    <button onClick={() => toggleSuspend(u)} className={`px-2.5 py-1 rounded-lg font-bold ${u.isSuspended ? 'bg-emerald-500/30 text-emerald-200' : 'bg-rose-500/30 text-rose-200'}`}>{u.isSuspended ? 'Réactiver' : 'Suspendre'}</button>
                  </div>
                </div>
              ))}
            </div>
          )}

          {sub === 'withdrawals' && (
            <div className="space-y-3">
              <div className="flex justify-between items-center gap-2">
                <div className="flex gap-1">{['all', 'pending', 'paid', 'rejected'].map(st => (
                  <button key={st} onClick={() => setWdFilter(st)} className={`px-2.5 py-1.5 rounded-xl text-[11px] font-bold ${wdFilter === st ? 'neon-btn' : 'neon-card'}`}>{st}</button>
                ))}</div>
                <button onClick={exportCsv} className="px-3 py-1.5 rounded-xl bg-cyan-500/20 border border-cyan-400/40 text-xs font-bold flex items-center gap-1"><Icons.Download className="w-3.5 h-3.5" />CSV</button>
              </div>
              {filteredW.map(w => (
                <div key={w.id} className="neon-card rounded-2xl p-3 space-y-2 text-xs">
                  <div className="flex justify-between">
                    <div><div className="font-black text-sm">{w.pseudo} — {w.amountHtg} HTG</div><div className="text-cyan-300 font-bold">MonCash: {w.phone}</div><div className="text-[10px] text-purple-300/70">{formatShortDate(w.createdAt)}</div></div>
                    <span className="font-bold uppercase text-amber-300">{w.status}</span>
                  </div>
                  {w.status === 'pending' && (
                    <div className="flex gap-2">
                      <button onClick={() => approveWd(w)} className="flex-1 py-2 rounded-xl bg-emerald-600 font-bold">✓ Valider (Payé)</button>
                      <button onClick={() => setRejModal(w)} className="flex-1 py-2 rounded-xl bg-rose-600 font-bold">✕ Refuser</button>
                    </div>
                  )}
                </div>
              ))}
            </div>
          )}

          {sub === 'orders' && (
            <div className="space-y-2.5">
              {ordList.map(o => (
                <div key={o.id} className="neon-card rounded-2xl p-3 space-y-2 text-xs">
                  <div className="flex justify-between">
                    <div><div className="font-black">{o.pseudo} — {o.itemId}</div><div className="text-amber-300 font-bold">{o.amountHtg} HTG • Tel: {o.phone}</div><div className="text-cyan-300">TX ID: {o.moncashTxId}</div></div>
                    <span className="font-bold">{o.status}</span>
                  </div>
                  {o.status === 'pending' && <button onClick={() => approveOrder(o)} className="w-full py-2 rounded-xl bg-emerald-600 font-bold">✓ Valider & Livrer automatiquement</button>}
                </div>
              ))}
            </div>
          )}

          {sub === 'settings' && (
            <div className="neon-card rounded-3xl p-4 space-y-3 text-xs">
              <div className="grid grid-cols-2 gap-2.5">
                <label className="space-y-1"><span>Points / 1 HTG</span><input type="number" value={cfgForm.pointsPerHtg} onChange={e => setCfgForm({ ...cfgForm, pointsPerHtg: Number(e.target.value) })} className="w-full px-3 py-2 rounded-xl bg-black/40 border border-purple-500/30" /></label>
                <label className="space-y-1"><span>Plafond pts / jour</span><input type="number" value={cfgForm.dailyPointsCap} onChange={e => setCfgForm({ ...cfgForm, dailyPointsCap: Number(e.target.value) })} className="w-full px-3 py-2 rounded-xl bg-black/40 border border-purple-500/30" /></label>
                <label className="space-y-1"><span>Retrait min (HTG)</span><input type="number" value={cfgForm.minWithdrawalHtg} onChange={e => setCfgForm({ ...cfgForm, minWithdrawalHtg: Number(e.target.value) })} className="w-full px-3 py-2 rounded-xl bg-black/40 border border-purple-500/30" /></label>
                <label className="space-y-1"><span>Rev. estimé / pub</span><input type="number" step="0.05" value={cfgForm.estRevenuePerAdHtg} onChange={e => setCfgForm({ ...cfgForm, estRevenuePerAdHtg: Number(e.target.value) })} className="w-full px-3 py-2 rounded-xl bg-black/40 border border-purple-500/30" /></label>
                <label className="space-y-1"><span>Seuil alerte payout (%)</span><input type="number" value={cfgForm.maxPayoutPercent} onChange={e => setCfgForm({ ...cfgForm, maxPayoutPercent: Number(e.target.value) })} className="w-full px-3 py-2 rounded-xl bg-black/40 border border-purple-500/30" /></label>
                <label className="space-y-1"><span>MonCash du jeu</span><input type="text" value={cfgForm.moncashNumber} onChange={e => setCfgForm({ ...cfgForm, moncashNumber: e.target.value })} className="w-full px-3 py-2 rounded-xl bg-black/40 border border-purple-500/30" /></label>
                <label className="space-y-1"><span>Bonus parrain (pts)</span><input type="number" value={cfgForm.referralBonusPoints} onChange={e => setCfgForm({ ...cfgForm, referralBonusPoints: Number(e.target.value) })} className="w-full px-3 py-2 rounded-xl bg-black/40 border border-purple-500/30" /></label>
                <label className="space-y-1"><span>Max parrainages</span><input type="number" value={cfgForm.referralMaxCount} onChange={e => setCfgForm({ ...cfgForm, referralMaxCount: Number(e.target.value) })} className="w-full px-3 py-2 rounded-xl bg-black/40 border border-purple-500/30" /></label>
              </div>
              <label className="block space-y-1"><span>ID Éditeur Pubs (ca-pub-...)</span><input type="text" placeholder="ca-pub-xxxxxxxxxxxxxxxx" value={cfgForm.adPublisherId || ''} onChange={e => setCfgForm({ ...cfgForm, adPublisherId: e.target.value })} className="w-full px-3 py-2 rounded-xl bg-black/40 border border-purple-500/30" /></label>
              <label className="block space-y-1"><span>Annonce globale</span><textarea rows={2} value={cfgForm.announcement || ''} onChange={e => setCfgForm({ ...cfgForm, announcement: e.target.value })} className="w-full px-3 py-2 rounded-xl bg-black/40 border border-purple-500/30" /></label>
              <label className="flex items-center gap-2 font-bold text-rose-300">
                <input type="checkbox" checked={Boolean(cfgForm.maintenanceMode)} onChange={e => setCfgForm({ ...cfgForm, maintenanceMode: e.target.checked })} />
                <span>Activer Mode Maintenance</span>
              </label>

              <div className="pt-2 border-t border-purple-500/20 space-y-2">
                <div className="font-bold text-cyan-300">Prix & Stock Boutique</div>
                {(cfgForm.shopItems || []).map((it, idx) => (
                  <div key={it.id} className="grid grid-cols-4 gap-1.5 items-center bg-black/30 p-2 rounded-xl">
                    <span className="font-bold truncate">{it.id}</span>
                    <input type="number" value={it.pointsPrice} onChange={e => updateShopItemField(idx, 'pointsPrice', Number(e.target.value))} className="px-2 py-1 rounded bg-black/50 border border-purple-500/30" title="Pts" />
                    <input type="number" value={it.htgPrice} onChange={e => updateShopItemField(idx, 'htgPrice', Number(e.target.value))} className="px-2 py-1 rounded bg-black/50 border border-purple-500/30" title="HTG" />
                    <div className="flex items-center gap-1">
                      <input type="number" value={it.stock} onChange={e => updateShopItemField(idx, 'stock', Number(e.target.value))} className="w-12 px-1.5 py-1 rounded bg-black/50 border border-purple-500/30" title="Stock" />
                      <input type="checkbox" checked={it.active} onChange={e => updateShopItemField(idx, 'active', e.target.checked)} />
                    </div>
                  </div>
                ))}
              </div>
              <button onClick={saveSettings} className="neon-btn w-full py-3 rounded-2xl font-bold text-sm">💾 Enregistrer tous les paramètres</button>
            </div>
          )}

          {sub === 'logs' && (
            <div className="space-y-2">
              {logsList.map(l => (
                <div key={l.id} className="neon-card rounded-2xl p-3 text-xs">
                  <div className="font-black text-amber-300">{l.action}</div>
                  <div className="text-purple-100">{l.details}</div>
                  <div className="text-[10px] text-purple-300/60">{l.adminEmail} • {formatShortDate(l.createdAt)}</div>
                </div>
              ))}
            </div>
          )}

          {rejModal && (
            <div className="fixed inset-0 z-50 bg-black/80 flex items-center justify-center p-4">
              <div className="neon-card w-full max-w-sm rounded-3xl p-5 space-y-3">
                <h3 className="font-bold text-rose-300">Motif du refus</h3>
                <input type="text" placeholder="Ex: Numéro MonCash invalide" value={rejReason} onChange={e => setRejReason(e.target.value)} className="w-full px-3 py-2.5 rounded-xl bg-black/40 border border-purple-500/30 text-sm" />
                <div className="flex gap-2">
                  <button onClick={() => setRejModal(null)} className="flex-1 py-2.5 rounded-xl bg-white/10 text-xs font-bold">Annuler</button>
                  <button onClick={submitRejectWd} className="flex-1 py-2.5 rounded-xl bg-rose-600 text-xs font-bold">Confirmer Refus</button>
                </div>
              </div>
            </div>
          )}
        </div>
      );
    }

    // ==================== NAVIGATION & SHELL PRINCIPAL ====================
    function Navbar({ tab, setTab }) {
      const { t } = useApp();
      const items = [
        { id: 'play', label: t.nav.play, Icon: Icons.Gamepad },
        { id: 'missions', label: t.nav.missions, Icon: Icons.Target },
        { id: 'shop', label: t.nav.shop, Icon: Icons.Bag },
        { id: 'wallet', label: t.nav.wallet, Icon: Icons.Wallet },
        { id: 'profile', label: t.nav.profile, Icon: Icons.User }
      ];
      return (
        <nav className="fixed bottom-0 left-0 right-0 z-40 bg-[#0d051c]/95 backdrop-blur-md border-t border-purple-500/25 px-1">
          <div className="max-w-md mx-auto flex justify-around items-center h-16">
            {items.map(({ id, label, Icon }) => {
              const active = tab === id;
              return (
                <button key={id} onClick={() => setTab(id)} className={`flex flex-col items-center justify-center w-16 py-1 rounded-xl transition-all ${active ? 'text-fuchsia-400 scale-105' : 'text-purple-200/60'}`}>
                  <div className={`p-1.5 rounded-xl ${active ? 'bg-fuchsia-500/20 shadow-[0_0_12px_rgba(236,72,153,0.4)]' : ''}`}><Icon className="w-5 h-5" /></div>
                  <span className="text-[11px] font-semibold mt-0.5 leading-none">{label}</span>
                </button>
              );
            })}
          </div>
        </nav>
      );
    }

    function MainShell() {
      const { authUser, userDoc, isAdmin, appConfig, lang, toggleLang, loading, toast, t } = useApp();
      const [tab, setTab] = useState('play');
      const [adminView, setAdminView] = useState(() => window.location.pathname === '/admin' || window.location.hash === '#admin');

      if (loading) {
        return <div className="min-h-screen flex items-center justify-center"><div className="w-10 h-10 rounded-full border-4 border-fuchsia-500 border-t-transparent animate-spin" /></div>;
      }
      if (!authUser || !userDoc) return <AuthScreen />;
      if (userDoc.isSuspended) {
        return (
          <div className="min-h-screen flex items-center justify-center p-6 text-center">
            <div className="neon-card rounded-3xl p-6 max-w-sm space-y-3">
              <Icons.Shield className="w-12 h-12 text-rose-500 mx-auto" />
              <p className="font-bold text-rose-300">{t.auth.suspended}</p>
            </div>
          </div>
        );
      }
      if (appConfig.maintenanceMode && !isAdmin) {
        return (
          <div className="min-h-screen flex items-center justify-center p-6 text-center">
            <div className="neon-card rounded-3xl p-6 max-w-sm space-y-3">
              <Icons.Alert className="w-12 h-12 text-amber-400 mx-auto" />
              <h2 className="font-black text-lg">{t.admin.maintenanceTitle}</h2>
              <p className="text-xs text-purple-200/80">{t.admin.maintenanceMsg}</p>
            </div>
          </div>
        );
      }

      if (adminView) {
        return (
          <div className="min-h-screen bg-[#090414]">
            <AdminPage onExit={() => { setAdminView(false); window.history.replaceState(null, '', '/'); }} />
            {toast && <div className="fixed top-4 left-1/2 -translate-x-1/2 z-50 px-4 py-2.5 rounded-2xl neon-card text-xs font-bold border-fuchsia-400/60">{toast.msg}</div>}
          </div>
        );
      }

      return (
        <div className="min-h-screen bg-[#090414]">
          <header className="sticky top-0 z-30 bg-[#0d051c]/90 backdrop-blur-md border-b border-purple-500/20 px-3 py-2">
            <div className="max-w-md mx-auto flex items-center justify-between">
              <div className="font-black text-sm bg-gradient-to-r from-fuchsia-400 to-amber-300 bg-clip-text text-transparent">Bubble Blast Gourdes</div>
              <div className="flex items-center gap-2">
                <span className="px-2.5 py-1 rounded-xl bg-amber-500/15 border border-amber-400/35 text-[11px] font-black text-amber-300">{userDoc.points || 0} pts</span>
                <span className="px-2.5 py-1 rounded-xl bg-emerald-500/15 border border-emerald-400/35 text-[11px] font-black text-emerald-300">{(userDoc.htgBalance || 0).toFixed(1)} G</span>
                <button onClick={toggleLang} className="px-2 py-1 rounded-xl bg-purple-800/60 border border-purple-400/30 text-[10px] font-bold">{lang === 'ht' ? 'HT' : 'FR'}</button>
              </div>
            </div>
            {appConfig.announcement && (
              <div className="max-w-md mx-auto mt-1.5 px-2.5 py-1 rounded-xl bg-fuchsia-500/15 border border-fuchsia-400/30 text-[11px] text-fuchsia-200 truncate">
                📢 {appConfig.announcement}
              </div>
            )}
          </header>

          {tab === 'play' && <PlayPage />}
          {tab === 'missions' && <MissionsPage />}
          {tab === 'shop' && <ShopPage />}
          {tab === 'wallet' && <WalletPage />}
          {tab === 'profile' && <ProfilePage onOpenAdmin={() => setAdminView(true)} />}

          <Navbar tab={tab} setTab={setTab} />

          {toast && (
            <div className={`fixed top-16 left-1/2 -translate-x-1/2 z-50 px-4 py-2.5 rounded-2xl text-xs font-bold shadow-lg ${toast.type === 'error' ? 'bg-rose-600' : toast.type === 'success' ? 'bg-emerald-600' : 'bg-purple-700'}`}>
              {toast.msg}
            </div>
          )}
        </div>
      );
    }

    function App() {
      return <AppProvider><MainShell /></AppProvider>;
    }

    ReactDOM.createRoot(document.getElementById('root')).render(<App />);
  </script>
</body>
</html>
```
