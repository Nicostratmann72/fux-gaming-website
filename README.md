# fux-gaming-website
Official website for the Fux-Gaming Rust server community.

export default function FuxGamingWebsite() { const admins = [ 'Fux', 'Shadow', 'Reaper', 'Ghost', ];

const gallery = [ 'https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=2070&auto=format&fit=crop', 'https://images.unsplash.com/photo-1511512578047-dfb367046420?q=80&w=2071&auto=format&fit=crop', 'https://images.unsplash.com/photo-1493711662062-fa541adb3fc8?q=80&w=2070&auto=format&fit=crop', ];

return ( <div className="min-h-screen bg-black text-white font-sans"> {/* Hero Section */} <section className="relative h-screen flex items-center justify-center bg-cover bg-center" style={{ backgroundImage: "url('https://images.unsplash.com/photo-1511512578047-dfb367046420?q=80&w=2071&auto=format&fit=crop')", }} > <div className="absolute inset-0 bg-black/70" />

<div className="relative z-10 text-center px-6 max-w-4xl">
      <h1 className="text-6xl md:text-8xl font-extrabold tracking-widest text-orange-500 drop-shadow-lg">
        FUX-GAMING
      </h1>

      <p className="mt-6 text-xl md:text-2xl text-gray-300">
        Post-Apocalyptic Rust Experience
      </p>

      <div className="mt-10 flex flex-col md:flex-row gap-4 justify-center">
        <button
          onClick={() =>
            navigator.clipboard.writeText('client.connect 88.99.241.119:28015')
          }
          className="bg-orange-600 hover:bg-orange-500 px-8 py-4 rounded-2xl text-lg font-bold shadow-2xl transition"
        >
          Server verbinden
        </button>

        <a
          href="#server"
          className="border border-orange-500 hover:bg-orange-500/20 px-8 py-4 rounded-2xl text-lg font-bold transition"
        >
          Server Infos
        </a>
      </div>
    </div>
  </section>

  {/* Server Info */}
  <section id="server" className="py-24 px-6 bg-zinc-950">
    <div className="max-w-6xl mx-auto grid md:grid-cols-2 gap-8">
      <div className="bg-zinc-900 border border-orange-500/30 rounded-3xl p-8 shadow-2xl">
        <h2 className="text-4xl font-bold text-orange-500 mb-6">
          Server Daten
        </h2>

        <div className="space-y-4 text-lg">
          <div>
            <span className="text-gray-400">Name:</span>{' '}
            <span className="font-bold">Fux-Gaming</span>
          </div>

          <div>
            <span className="text-gray-400">IP:</span>{' '}
            <span className="font-bold">88.99.241.119</span>
          </div>

          <div>
            <span className="text-gray-400">Port:</span>{' '}
            <span className="font-bold">28015</span>
          </div>

          <div>
            <span className="text-gray-400">Spiel:</span>{' '}
            <span className="font-bold">Rust</span>
          </div>
        </div>
      </div>

      <div className="bg-zinc-900 border border-orange-500/30 rounded-3xl p-8 shadow-2xl">
        <h2 className="text-4xl font-bold text-orange-500 mb-6">
          Features
        </h2>

        <ul className="space-y-4 text-lg text-gray-300">
          <li>✔ Professionelles PvP Erlebnis</li>
          <li>✔ Post-Apocalyptic Design</li>
          <li>✔ Aktive Admins</li>
          <li>✔ Events & Raids</li>
          <li>✔ Optimierte Performance</li>
          <li>✔ Faire Community</li>
        </ul>
      </div>
    </div>
  </section>

  {/* Rules */}
  <section className="py-24 px-6 bg-black">
    <div className="max-w-5xl mx-auto text-center">
      <h2 className="text-5xl font-bold text-orange-500 mb-12">
        Server Regeln
      </h2>

      <div className="grid md:grid-cols-3 gap-6">
        {[
          'Kein Cheating',
          'Respekt gegenüber Spielern',
          'Keine toxischen Beleidigungen',
          'Fair Play',
          'Kein Exploiting',
          'Admins respektieren',
        ].map((rule, index) => (
          <div
            key={index}
            className="bg-zinc-900 border border-zinc-700 rounded-2xl p-6 hover:border-orange-500 transition"
          >
            <p className="text-lg font-semibold">{rule}</p>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* Join Section */}
  <section className="py-28 px-6 bg-zinc-950 text-center">
    <h2 className="text-6xl font-black text-orange-500 mb-6">
      JOIN THE WASTELAND
    </h2>

    <p className="text-xl text-gray-400 max-w-2xl mx-auto mb-10">
      Kämpfe ums Überleben auf einem der härtesten Rust Server.
      Baue deine Base, gründe Allianzen und dominiere die Welt von
      Fux-Gaming.
    </p>

    <button
      onClick={() =>
        navigator.clipboard.writeText('client.connect 88.99.241.119:28015')
      }
      className="bg-orange-600 hover:bg-orange-500 px-10 py-5 rounded-2xl text-xl font-bold shadow-2xl transition"
    >
      Jetzt verbinden
    </button>
  </section>

  {{/* VIP Shop */}
  <section className="py-24 px-6 bg-black">
    <div className="max-w-6xl mx-auto text-center">
      <h2 className="text-5xl font-bold text-orange-500 mb-12">
        VIP SHOP
      </h2>

      <div className="grid md:grid-cols-3 gap-8">
        {[
          {
            name: 'Survivor',
            price: '4.99€',
            perks: ['VIP Kit', 'Queue Skip', 'Clan Tag'],
          },
          {
            name: 'Warlord',
            price: '9.99€',
            perks: ['Extra Loot', 'VIP Commands', 'Skin Pack'],
          },
          {
            name: 'Apocalypse Elite',
            price: '19.99€',
            perks: ['Exclusive Items', 'Priority Support', 'Elite Tag'],
          },
        ].map((pkg, i) => (
          <div
            key={i}
            className="bg-zinc-900 border border-orange-500/30 rounded-3xl p-8 shadow-2xl"
          >
            <h3 className="text-3xl font-bold text-orange-500 mb-4">
              {pkg.name}
            </h3>
            <p className="text-4xl font-black mb-6">{pkg.price}</p>
            <ul className="space-y-3 text-gray-300 mb-8">
              {pkg.perks.map((perk, idx) => (
                <li key={idx}>✔ {perk}</li>
              ))}
            </ul>
            <button className="bg-orange-600 hover:bg-orange-500 px-6 py-3 rounded-xl font-bold transition">
              Kaufen
            </button>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* Team */}
  <section className="py-24 px-6 bg-zinc-950">
    <div className="max-w-6xl mx-auto text-center">
      <h2 className="text-5xl font-bold text-orange-500 mb-12">
        SERVER TEAM
      </h2>

      <div className="grid md:grid-cols-4 gap-6">
        {admins.map((admin, index) => (
          <div
            key={index}
            className="bg-zinc-900 border border-zinc-700 rounded-3xl p-8 hover:border-orange-500 transition"
          >
            <div className="w-24 h-24 rounded-full bg-orange-600 mx-auto mb-6" />
            <h3 className="text-2xl font-bold">{admin}</h3>
            <p className="text-gray-400 mt-2">Administrator</p>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* Wipe Info */}
  <section className="py-24 px-6 bg-black text-center">
    <h2 className="text-5xl font-bold text-orange-500 mb-10">
      WIPE INFORMATION
    </h2>

    <div className="max-w-4xl mx-auto bg-zinc-900 border border-orange-500/20 rounded-3xl p-10 shadow-2xl">
      <p className="text-2xl mb-6">
        Server Wipe jeden Donnerstag um 18:00 Uhr.
      </p>

      <p className="text-gray-400 text-lg">
        Blueprints werden monatlich zurückgesetzt. Events und neue Maps
        erscheinen regelmäßig.
      </p>
    </div>
  </section>

  {/* Events */}
  <section className="py-24 px-6 bg-zinc-950">
    <div className="max-w-6xl mx-auto text-center">
      <h2 className="text-5xl font-bold text-orange-500 mb-12">
        EVENTS
      </h2>

      <div className="grid md:grid-cols-3 gap-8">
        {[
          'Raid Events',
          'Zombie Survival',
          'PvP Tournament',
          'Helicopter Battles',
          'King of the Hill',
          'Loot Drop Madness',
        ].map((event, i) => (
          <div
            key={i}
            className="bg-zinc-900 rounded-3xl border border-zinc-700 p-8 hover:border-orange-500 transition"
          >
            <h3 className="text-2xl font-bold">{event}</h3>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* Gallery */}
  <section className="py-24 px-6 bg-black">
    <div className="max-w-7xl mx-auto text-center">
      <h2 className="text-5xl font-bold text-orange-500 mb-12">
        GALLERY
      </h2>

      <div className="grid md:grid-cols-3 gap-6">
        {gallery.map((img, index) => (
          <img
            key={index}
            src={img}
            alt="Rust"
            className="rounded-3xl h-80 w-full object-cover border border-zinc-700 hover:scale-105 transition duration-300"
          />
        ))}
      </div>
    </div>
  </section>

  {/* Discord */}
  <section className="py-24 px-6 bg-zinc-950 text-center">
    <h2 className="text-5xl font-bold text-orange-500 mb-6">
      DISCORD COMMUNITY
    </h2>

    <p className="text-gray-400 text-xl mb-8">
      Trete unserer Community bei und bleibe über Events und Updates
      informiert.
    </p>

    <button className="bg-indigo-600 hover:bg-indigo-500 px-10 py-5 rounded-2xl text-xl font-bold shadow-2xl transition">
      Discord beitreten
    </button>
  </section>

  {/* Footer */}
  <footer className="bg-black border-t border-zinc-800 py-10 text-center text-gray-500">
    <p>© 2026 Fux-Gaming Rust Server • All Rights Reserved</p>
  </footer>
</div>

); }
