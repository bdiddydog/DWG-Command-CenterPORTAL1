export default function WDSWeatherPortalClone() {
  const forecast = [
    {
      region: "Wilmington",
      temp: "74°F",
      condition: "Partly Cloudy",
      wind: "SW 12 mph",
      risk: "Low"
    },
    {
      region: "Dover",
      temp: "76°F",
      condition: "Sunny",
      wind: "S 10 mph",
      risk: "Low"
    },
    {
      region: "Georgetown",
      temp: "77°F",
      condition: "Warm & Breezy",
      wind: "SW 14 mph",
      risk: "Moderate"
    }
  ];

  const alerts = [
    "Spotty showers possible late tonight",
    "Warmup continues through midweek",
    "Localized downpours possible Thursday"
  ];

  return (
    <div className="min-h-screen bg-slate-950 text-white font-sans">
      {/* Header */}
      <header className="border-b border-slate-800 bg-slate-900/80 backdrop-blur sticky top-0 z-50">
        <div className="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
          <div>
            <h1 className="text-3xl font-bold tracking-wide text-cyan-400">
              DWG Weather Portal
            </h1>
            <p className="text-slate-400 text-sm">
              Delaware Forecast & Weather Decision Dashboard
            </p>
          </div>

          <div className="flex gap-3">
            <button className="bg-cyan-500 hover:bg-cyan-400 transition px-4 py-2 rounded-xl font-semibold text-slate-950 shadow-lg">
              Forecast
            </button>
            <button className="bg-slate-800 hover:bg-slate-700 transition px-4 py-2 rounded-xl">
              Radar
            </button>
            <button className="bg-slate-800 hover:bg-slate-700 transition px-4 py-2 rounded-xl">
              Models
            </button>
          </div>
        </div>
      </header>

      {/* Hero */}
      <section className="max-w-7xl mx-auto px-6 py-8">
        <div className="grid lg:grid-cols-3 gap-6">
          {/* Main Forecast */}
          <div className="lg:col-span-2 bg-gradient-to-br from-slate-900 to-slate-800 rounded-3xl p-6 shadow-2xl border border-slate-700">
            <div className="flex justify-between items-start mb-6">
              <div>
                <h2 className="text-2xl font-bold text-cyan-300">
                  Delaware Forecast Center
                </h2>
                <p className="text-slate-400 mt-1">
                  Live regional weather analysis and forecast trends.
                </p>
              </div>

              <div className="bg-slate-950/60 px-4 py-2 rounded-2xl border border-slate-700">
                <div className="text-xs text-slate-400">Updated</div>
                <div className="font-semibold">8:45 PM EDT</div>
              </div>
            </div>

            <div className="h-72 rounded-2xl overflow-hidden border border-slate-700 bg-black relative">
              <img
                src="https://images.unsplash.com/photo-1504608524841-42fe6f032b4b?q=80&w=1600&auto=format&fit=crop"
                alt="Radar"
                className="w-full h-full object-cover opacity-70"
              />

              <div className="absolute inset-0 bg-gradient-to-t from-black via-black/20 to-transparent" />

              <div className="absolute bottom-5 left-5">
                <div className="text-4xl font-bold">74°F</div>
                <div className="text-cyan-300 text-lg">
                  Warm • Humid • Slight Storm Risk
                </div>
              </div>
            </div>
          </div>

          {/* Alerts */}
          <div className="bg-slate-900 rounded-3xl p-6 border border-slate-700 shadow-2xl">
            <h3 className="text-xl font-bold text-red-400 mb-4">
              Weather Headlines
            </h3>

            <div className="space-y-4">
              {alerts.map((alert, index) => (
                <div
                  key={index}
                  className="bg-slate-800 rounded-2xl p-4 border border-slate-700"
                >
                  <div className="flex gap-3 items-start">
                    <div className="w-3 h-3 rounded-full bg-yellow-400 mt-1.5" />
                    <p className="text-slate-200 text-sm leading-relaxed">
                      {alert}
                    </p>
                  </div>
                </div>
              ))}
            </div>

            <div className="mt-6 rounded-2xl bg-gradient-to-r from-cyan-500 to-blue-600 p-5 text-slate-950 shadow-lg">
              <h4 className="font-bold text-lg">DWG Storm Mode</h4>
              <p className="text-sm mt-2 font-medium">
                No major severe weather expected tonight. Rain chances increase later this week.
              </p>
            </div>
          </div>
        </div>
      </section>

      {/* Forecast Cards */}
      <section className="max-w-7xl mx-auto px-6 pb-10">
        <div className="flex items-center justify-between mb-5">
          <h2 className="text-2xl font-bold text-cyan-300">
            Delaware Regional Forecast
          </h2>

          <div className="text-sm text-slate-400">
            Data Over Drama ™
          </div>
        </div>

        <div className="grid md:grid-cols-3 gap-6">
          {forecast.map((city, index) => (
            <div
              key={index}
              className="bg-slate-900 rounded-3xl p-6 border border-slate-700 hover:border-cyan-500 transition-all duration-300 hover:-translate-y-1 shadow-xl"
            >
              <div className="flex justify-between items-center mb-5">
                <div>
                  <h3 className="text-xl font-bold">{city.region}</h3>
                  <p className="text-slate-400 text-sm">
                    Delaware Region
                  </p>
                </div>

                <div className="text-4xl">⛅</div>
              </div>

              <div className="text-5xl font-black text-cyan-400 mb-4">
                {city.temp}
              </div>

              <div className="space-y-2 text-sm">
                <div className="flex justify-between border-b border-slate-800 pb-2">
                  <span className="text-slate-400">Condition</span>
                  <span>{city.condition}</span>
                </div>

                <div className="flex justify-between border-b border-slate-800 pb-2">
                  <span className="text-slate-400">Wind</span>
                  <span>{city.wind}</span>
                </div>

                <div className="flex justify-between">
                  <span className="text-slate-400">Risk Level</span>
                  <span className="text-green-400 font-semibold">
                    {city.risk}
                  </span>
                </div>
              </div>
            </div>
          ))}
        </div>
      </section>

      {/* Bottom Grid */}
      <section className="max-w-7xl mx-auto px-6 pb-14">
        <div className="grid lg:grid-cols-2 gap-6">
          <div className="bg-slate-900 rounded-3xl p-6 border border-slate-700 shadow-xl">
            <h3 className="text-xl font-bold text-cyan-300 mb-4">
              Forecast Discussion
            </h3>

            <div className="space-y-4 text-slate-300 leading-relaxed text-sm">
              <p>
                A warm and increasingly humid southwest flow will continue across Delaware over the next several days.
              </p>

              <p>
                Scattered showers and thunderstorms become more likely late Thursday into Friday as a frontal boundary approaches from the west.
              </p>

              <p>
                While widespread severe weather is not currently expected, localized heavy rain and gusty winds may develop in stronger storms.
              </p>
            </div>
          </div>

          <div className="bg-slate-900 rounded-3xl p-6 border border-slate-700 shadow-xl">
            <h3 className="text-xl font-bold text-cyan-300 mb-4">
              Quick Metrics
            </h3>

            <div className="grid grid-cols-2 gap-4">
              <div className="bg-slate-800 rounded-2xl p-4">
                <div className="text-slate-400 text-sm">Dewpoint</div>
                <div className="text-3xl font-bold text-cyan-400 mt-2">
                  63°F
                </div>
              </div>

              <div className="bg-slate-800 rounded-2xl p-4">
                <div className="text-slate-400 text-sm">Wind Gust</div>
                <div className="text-3xl font-bold text-cyan-400 mt-2">
                  22 mph
                </div>
              </div>

              <div className="bg-slate-800 rounded-2xl p-4">
                <div className="text-slate-400 text-sm">Pressure</div>
                <div className="text-3xl font-bold text-cyan-400 mt-2">
                  30.12
                </div>
              </div>

              <div className="bg-slate-800 rounded-2xl p-4">
                <div className="text-slate-400 text-sm">Rain Chance</div>
                <div className="text-3xl font-bold text-cyan-400 mt-2">
                  40%
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>
  );
}
