# PULSE-import { useState } from "react";
import { motion } from "framer-motion";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { Check, ArrowRight, PlayCircle, Shield, Activity, Smartphone, Gauge, LineChart, Star, Twitter, Instagram, Facebook } from "lucide-react";

// ==============================================
// PULSE+ — Premium, elegant landing page
// Inspired by whoop.com (dark, minimal, product-first)
// Stack: React + Tailwind + shadcn/ui + Framer Motion + Lucide icons
// ==============================================
// HOW TO USE IMAGES/LOGOS:
// 1) Replace the placeholders below (src="/assets/...") with your real files.
// 2) Keep transparent PNGs for logos if possible for a clean look.
// 3) For sections where images are intentionally empty, look for
//    the comment "// TODO: add your product photo here".
// ==============================================

const nav = [
  { label: "Produto", href: "#produto" },
  { label: "Performance", href: "#performance" },
  { label: "App", href: "#app" },
  { label: "Testemunhos", href: "#testemunhos" },
  { label: "FAQ", href: "#faq" },
];

const features = [
  {
    icon: Activity,
    title: "Monitorização 24/7",
    desc: "Sono, recuperação, esforço diário e variabilidade do ritmo cardíaco em tempo real.",
  },
  {
    icon: Gauge,
    title: "Métricas acionáveis",
    desc: "Indicadores claros para treinar melhor, descansar na hora certa e evoluir com segurança.",
  },
  {
    icon: Shield,
    title: "Nuvem segura",
    desc: "Os teus dados são encriptados e podem ser exportados quando quiseres.",
  },
  {
    icon: LineChart,
    title: "Relatórios inteligentes",
    desc: "Tendências semanais e recomendações personalizadas para ganhos consistentes.",
  },
];

const testimonials = [
  {
    quote:
      "Sinto finalmente que treino com propósito. As métricas de recuperação mudaram a minha rotina.",
    name: "Rita A.",
    role: "Atleta amadora",
  },
  {
    quote:
      "Passei a dormir melhor e a render mais no trabalho. Simples e eficaz.",
    name: "Miguel C.",
    role: "Gestor",
  },
  {
    quote:
      "A app é linda e objetiva. Menos ruído, mais ação.",
    name: "Carolina D.",
    role: "Personal Trainer",
  },
];

export default function PulseLanding() {
  const [playing, setPlaying] = useState(false);

  return (
    <div className="min-h-screen bg-black text-white antialiased">
      {/* Announcement Bar */}
      <div className="w-full bg-zinc-900 text-zinc-200 text-center text-sm py-2">
        <span className="opacity-80">Envios grátis em pré-venda • Devolução em 30 dias</span>
      </div>

      {/* Navbar */}
      <header className="sticky top-0 z-50 backdrop-blur supports-[backdrop-filter]:bg-black/50 bg-black/70">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="h-16 flex items-center justify-between">
            <a href="#" className="flex items-center gap-3 group">
              {/* LOGO — substitui pelo teu ficheiro */}
              <img
                src="/assets/logo-pulse.png" // TODO: coloca aqui o teu logo principal (PNG/SVG)
                alt="PULSE+"
                className="h-8 w-auto drop-shadow-sm group-hover:opacity-90"
              />
              <span className="sr-only">Pulse+</span>
            </a>

            <nav className="hidden md:flex items-center gap-8 text-sm text-zinc-300">
              {nav.map((item) => (
                <a
                  key={item.label}
                  href={item.href}
                  className="hover:text-white transition"
                >
                  {item.label}
                </a>
              ))}
            </nav>

            <div className="flex items-center gap-3">
              <Button className="hidden sm:inline-flex bg-white text-black hover:bg-zinc-200 rounded-2xl px-5">
                Comprar agora
              </Button>
              <Button variant="outline" className="rounded-2xl border-zinc-700 text-zinc-200 hover:bg-zinc-900">
                Iniciar sessão
              </Button>
            </div>
          </div>
        </div>
      </header>

      {/* Hero */}
      <section className="relative overflow-hidden">
        <div className="absolute inset-0 pointer-events-none opacity-20" aria-hidden>
          <div className="absolute -top-24 -left-24 h-96 w-96 bg-cyan-500/20 rounded-full blur-3xl" />
          <div className="absolute -bottom-24 -right-24 h-96 w-96 bg-emerald-500/20 rounded-full blur-3xl" />
        </div>

        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-20 md:py-28">
          <div className="grid md:grid-cols-2 gap-10 items-center">
            <div>
              <motion.h1
                initial={{ opacity: 0, y: 10 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.6 }}
                className="text-4xl sm:text-5xl md:text-6xl font-semibold tracking-tight"
              >
                Own your performance.
              </motion.h1>
              <p className="mt-6 text-lg text-zinc-300 max-w-xl">
                Um ecossistema de monitorização pensado para atletas e equipas que valorizam
                dados claros, design premium e resultados reais.
              </p>

              <div className="mt-8 flex flex-col sm:flex-row gap-3">
                <Button className="bg-white text-black hover:bg-zinc-200 rounded-2xl px-6 py-6 text-base">
                  Explorar produto <ArrowRight className="ml-2 h-4 w-4" />
                </Button>
                <Button
                  variant="outline"
                  className="rounded-2xl border-zinc-700 text-zinc-200 hover:bg-zinc-900"
                  onClick={() => setPlaying(true)}
                >
                  <PlayCircle className="mr-2 h-5 w-5" /> Ver demo
                </Button>
              </div>

              {/* Logos / Marcas */}
              <div className="mt-10 flex items-center gap-6 opacity-70">
                {/* Substitui estes src pelos teus ficheiros de logo */}
                <img src="/assets/logo-partner-1.png" alt="Parceiro 1" className="h-6 w-auto" />
                <img src="/assets/logo-partner-2.png" alt="Parceiro 2" className="h-6 w-auto" />
                <img src="/assets/logo-partner-3.png" alt="Parceiro 3" className="h-6 w-auto" />
              </div>
            </div>

            <div className="relative">
              <div className="aspect-[4/5] w-full rounded-3xl bg-gradient-to-br from-zinc-900 to-zinc-800 ring-1 ring-white/10 shadow-2xl p-4 flex items-center justify-center">
                {/* TODO: add your product photo here */}
                <div className="h-full w-full rounded-2xl bg-zinc-950 flex items-center justify-center">
                  <span className="text-zinc-500">A tua foto do produto</span>
                </div>
              </div>

              {/* Floating metrics */}
              <motion.div
                initial={{ opacity: 0, y: 20 }}
                whileInView={{ opacity: 1, y: 0 }}
                viewport={{ once: true }}
                transition={{ delay: 0.2 }}
                className="absolute -bottom-6 left-6 bg-white text-black rounded-2xl px-5 py-4 shadow-xl"
              >
                <div className="text-xs uppercase tracking-widest text-zinc-600">HRV</div>
                <div className="text-2xl font-semibold">102 ms</div>
              </motion.div>

              <motion.div
                initial={{ opacity: 0, y: 20 }}
                whileInView={{ opacity: 1, y: 0 }}
                viewport={{ once: true }}
                transition={{ delay: 0.35 }}
                className="absolute -top-6 right-0 bg-zinc-900 border border-white/10 rounded-2xl px-5 py-4 shadow-xl"
              >
                <div className="text-xs uppercase tracking-widest text-zinc-400">Recovery</div>
                <div className="text-2xl font-semibold text-emerald-400">82%</div>
              </motion.div>
            </div>
          </div>
        </div>
      </section>

      {/* Product Section */}
      <section id="produto" className="py-20 md:py-28 border-t border-white/10 bg-gradient-to-b from-black to-zinc-950">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="grid md:grid-cols-2 gap-12 items-center">
            <div className="space-y-6">
              <h2 className="text-3xl md:text-5xl font-semibold tracking-tight">Menos ruído. Mais clareza.</h2>
              <p className="text-zinc-300">
                Um wearable leve e discreto com sensores de última geração e autonomia para
                acompanhar o teu dia inteiro.
              </p>
              <ul className="space-y-3 text-zinc-200">
                {[
                  "Pulseira confortável e resistente à água",
                  "Sincronização automática e atualizações OTA",
                  "Integração com Apple Health, Google Fit e Strava",
                ].map((item) => (
                  <li key={item} className="flex items-start gap-3">
                    <Check className="mt-0.5 h-5 w-5 text-emerald-400" />
                    <span>{item}</span>
                  </li>
                ))}
              </ul>
              <div className="pt-2">
                <Button className="bg-white text-black hover:bg-zinc-200 rounded-2xl px-6 py-6 text-base">
                  Ver especificações
                </Button>
              </div>
            </div>

            <div className="grid grid-cols-2 gap-4">
              {/* TODO: add your product photos */}
              <div className="aspect-square rounded-2xl bg-zinc-900 ring-1 ring-white/10" />
              <div className="aspect-square rounded-2xl bg-zinc-900 ring-1 ring-white/10" />
              <div className="aspect-square rounded-2xl bg-zinc-900 ring-1 ring-white/10" />
              <div className="aspect-square rounded-2xl bg-zinc-900 ring-1 ring-white/10" />
            </div>
          </div>

          {/* Feature cards */}
          <div className="mt-16 grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            {features.map((f) => (
              <Card key={f.title} className="bg-zinc-950 border-white/10 rounded-3xl">
                <CardContent className="p-6">
                  <f.icon className="h-6 w-6" />
                  <h3 className="mt-4 text-lg font-medium">{f.title}</h3>
                  <p className="mt-2 text-sm text-zinc-400">{f.desc}</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* Performance Section */}
      <section id="performance" className="py-20 md:py-28">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="grid md:grid-cols-2 gap-12 items-center">
            <div className="order-2 md:order-1">
              <div className="aspect-[16/10] w-full rounded-2xl bg-zinc-900 ring-1 ring-white/10 flex items-center justify-center">
                {/* TODO: add a performance chart screenshot */}
                <span className="text-zinc-500">Gráfico de performance</span>
              </div>
            </div>
            <div className="order-1 md:order-2">
              <h2 className="text-3xl md:text-5xl font-semibold tracking-tight">Dados que te fazem agir.</h2>
              <p className="mt-6 text-zinc-300">
                Vê como o sono afeta o teu esforço diário, quando aumentar carga e quando
                abrandar. Visualizações objetivas para decisões melhores.
              </p>
              <div className="mt-8 grid sm:grid-cols-3 gap-4">
                {[
                  { label: "Sono", value: "7h 42m" },
                  { label: "Recuperação", value: "82%" },
                  { label: "Esforço", value: "12.4" },
                ].map((m) => (
                  <div key={m.label} className="rounded-2xl bg-zinc-900 ring-1 ring-white/10 p-5">
                    <div className="text-zinc-400 text-xs tracking-widest uppercase">{m.label}</div>
                    <div className="text-3xl font-semibold mt-1">{m.value}</div>
                  </div>
                ))}
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* App Section */}
      <section id="app" className="py-20 md:py-28 border-y border-white/10 bg-zinc-950">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="grid md:grid-cols-2 gap-12 items-center">
            <div>
              <h2 className="text-3xl md:text-5xl font-semibold tracking-tight">Uma app feita para o dia a dia.</h2>
              <p className="mt-6 text-zinc-300">
                Configuração em minutos, insights instantâneos e recomendações baseadas no teu
                histórico. Tudo num design limpo.
              </p>
              <ul className="mt-6 space-y-3 text-zinc-200">
                {[
                  "Alertas de recuperação baixos",
                  "Objetivos semanais e badges",
                  "Partilha com treinador e equipa",
                ].map((item) => (
                  <li key={item} className="flex items-start gap-3">
                    <Smartphone className="mt-0.5 h-5 w-5 text-cyan-400" />
                    <span>{item}</span>
                  </li>
                ))}
              </ul>
            </div>
            <div>
              <div className="aspect-[9/19] mx-auto w-72 rounded-[2.5rem] bg-zinc-900 ring-1 ring-white/10 p-3">
                {/* TODO: add app screen here */}
                <div className="h-full w-full rounded-[2rem] bg-black flex items-center justify-center">
                  <span className="text-zinc-500">Screenshot da App</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Testimonials */}
      <section id="testemunhos" className="py-20 md:py-28">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="flex items-end justify-between">
            <h2 className="text-3xl md:text-5xl font-semibold tracking-tight">O que dizem os atletas.</h2>
            <div className="hidden md:flex items-center gap-3 text-zinc-400">
              <Star className="h-5 w-5" /> 4.9/5 (1.200 reviews)
            </div>
          </div>

          <div className="mt-10 grid md:grid-cols-3 gap-6">
            {testimonials.map((t, i) => (
              <Card key={i} className="bg-zinc-950 border-white/10 rounded-3xl">
                <CardContent className="p-6">
                  <p className="text-zinc-200">“{t.quote}”</p>
                  <div className="mt-6 text-sm text-zinc-400">{t.name} • {t.role}</div>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* CTA Pricing */}
      <section className="py-16 md:py-24 bg-gradient-to-b from-zinc-950 to-black border-t border-white/10">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div className="grid lg:grid-cols-2 gap-8 items-center">
            <div>
              <h2 className="text-3xl md:text-5xl font-semibold tracking-tight">Começa hoje. Cancela quando quiseres.</h2>
              <p className="mt-6 text-zinc-300 max-w-xl">
                Escolhe o plano que se adapta a ti. Suporte dedicado para equipas e clubes.
              </p>
            </div>
            <Card className="bg-white text-black rounded-3xl">
              <CardContent className="p-8">
                <div className="flex items-baseline gap-2">
                  <div className="text-5xl font-semibold">€24</div>
                  <div className="text-zinc-600">/mês</div>
                </div>
                <ul className="mt-6 space-y-2 text-zinc-700">
                  {[
                    "Acesso completo à app",
                    "Relatórios semanais e mensais",
                    "Garantia de 30 dias",
                  ].map((p) => (
                    <li key={p} className="flex items-start gap-2">
                      <Check className="h-5 w-5" /> {p}
                    </li>
                  ))}
                </ul>
                <Button className="mt-6 w-full rounded-2xl" size="lg">Comprar agora</Button>
              </CardContent>
            </Card>
          </div>
        </div>
      </section>

      {/* FAQ */}
      <section id="faq" className="py-20 md:py-28">
        <div className="mx-auto max-w-5xl px-4 sm:px-6 lg:px-8">
          <h2 className="text-3xl md:text-5xl font-semibold tracking-tight text-center">Perguntas frequentes</h2>
          <div className="mt-10 grid md:grid-cols-2 gap-6">
            {[
              {
                q: "É compatível com o meu smartphone?",
                a: "Sim. iOS e Android com Bluetooth Low Energy.",
              },
              {
                q: "Posso usar para natação?",
                a: "O dispositivo é resistente à água até 50m.",
              },
              {
                q: "Como funcionam os planos?",
                a: "Pagamento mensal, sem fidelização. Podes cancelar a qualquer momento.",
              },
              {
                q: "Posso exportar os meus dados?",
                a: "Claro. CSV e integrações com serviços terceiros.",
              },
            ].map((item, i) => (
              <div key={i} className="rounded-2xl bg-zinc-950 ring-1 ring-white/10 p-6">
                <div className="font-medium">{item.q}</div>
                <p className="mt-2 text-zinc-400 text-sm">{item.a}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="border-t border-white/10">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-12">
          <div className="flex flex-col md:flex-row md:items-center md:justify-between gap-6">
            <div className="flex items-center gap-3">
              {/* Footer logo — substitui pelo teu ficheiro */}
              <img src="/assets/logo-pulse-mark.png" alt="PULSE+" className="h-7 w-auto" />
              <span className="text-zinc-400">© {new Date().getFullYear()} Pulse+. Todos os direitos reservados.</span>
            </div>
            <div className="flex items-center gap-4 text-zinc-400">
              <a href="#" aria-label="Twitter"><Twitter className="h-5 w-5" /></a>
              <a href="#" aria-label="Instagram"><Instagram className="h-5 w-5" /></a>
              <a href="#" aria-label="Facebook"><Facebook className="h-5 w-5" /></a>
            </div>
          </div>
        </div>
      </footer>

      {/* Simple lightbox for demo video (substitui o iframe pela tua media) */}
      {playing && (
        <div className="fixed inset-0 z-[60] bg-black/80 flex items-center justify-center p-6" onClick={() => setPlaying(false)}>
          <div className="relative w-full max-w-4xl aspect-video">
            <iframe
              className="absolute inset-0 h-full w-full rounded-2xl"
              src="https://www.youtube.com/embed/dQw4w9WgXcQ?autoplay=1" // TODO: troca pelo teu vídeo
              title="Pulse+ Demo"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowFullScreen
            />
          </div>
        </div>
      )}
    </div>
  );
}
