# Vrindavan-Mishra
export default function PortfolioWebsite() {
  const projects = [
    {
      title: 'Global Treasury Operations',
      description: 'Managed end-to-end treasury operations across 12+ countries overseeing $10M+ in daily cash movements and liquidity planning.',
      tech: 'Treasury Management, Cash Flow Forecasting, FX Risk'
    },
    {
      title: 'Multi-Entity Cash Pooling Initiative',
      description: 'Designed and implemented cash pooling structures that optimized liquidity and reduced annual banking and interest costs.',
      tech: 'Global Banking, Liquidity Management, Treasury Strategy'
    },
    {
      title: 'AI in Finance & Treasury',
      description: 'Integrated AI-driven insights into finance and treasury processes to improve forecasting, analytics, and operational efficiency.',
      tech: 'AI in Finance, Treasury Analytics, Automation'
    }
  ];

  const skills = [
    'Treasury Operations',
    'Global Cash Management',
    'Liquidity Planning',
    'FX Risk Mitigation',
    'Cash Flow Forecasting',
    'Bank Reconciliations',
    'SOX Compliance',
    'Debt Management',
    'AI in Finance',
    'SAP FICO',
    'Hyperion',
    'Oracle BI'
  ];

  return (
    <div className="min-h-screen bg-black text-white font-sans">
      {/* Navbar */}
      <nav className="flex justify-between items-center px-8 py-6 border-b border-gray-800 sticky top-0 bg-black/80 backdrop-blur z-50">
        <h1 className="text-2xl font-bold tracking-wide">Vrindavan Mishra</h1>

        <div className="flex gap-6 text-sm md:text-base">
          <a href="#about" className="hover:text-gray-300 transition">About</a>
          <a href="#blog" className="hover:text-gray-300 transition">Blog</a>
          <a href="#projects" className="hover:text-gray-300 transition">Projects</a>
          <a href="#skills" className="hover:text-gray-300 transition">Skills</a>
          <a href="#contact" className="hover:text-gray-300 transition">Contact</a>
        </div>
      </nav>

      {/* Hero Section */}
      <section className="flex flex-col items-center justify-center text-center px-6 py-28">
        <img
          src="/mnt/data/IMG-20220117-WA0002.jpg"
          alt="Vrindavan Mishra"
          className="w-40 h-40 rounded-full object-cover mb-8 shadow-2xl border-4 border-gray-800"
        />

        <h2 className="text-5xl md:text-7xl font-extrabold mb-6 leading-tight">
          Hi, I'm <span className="text-gray-300">Vrindavan Mishra</span>
        </h2>

        <p className="max-w-2xl text-lg md:text-xl text-gray-400 leading-relaxed mb-10">
          Senior Treasury Professional with 14+ years of experience in corporate treasury, liquidity management, cash forecasting, FX risk mitigation, and AI-driven finance transformation.
        </p>

        <div className="flex flex-wrap gap-4 justify-center">
          <a
            href="#projects"
            className="px-8 py-3 rounded-2xl bg-white text-black font-semibold hover:scale-105 transition"
          >
            View Projects
          </a>

          <a
            href="#contact"
            className="px-8 py-3 rounded-2xl border border-gray-600 hover:bg-gray-900 transition"
          >
            Contact Me
          </a>
        </div>
      </section>

      {/* About */}
      <section id="about" className="px-8 md:px-20 py-24 border-t border-gray-900">
        <div className="max-w-5xl mx-auto grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h3 className="text-4xl font-bold mb-6">About Me</h3>
            <p className="text-gray-400 leading-8 text-lg">
              Results-driven Treasury Professional experienced in global treasury operations, banking relationships, cash flow optimization, and financial transformation initiatives. Skilled in managing liquidity across international markets, implementing treasury controls, and driving strategic financial planning.
            </p>
          </div>

          <div className="bg-gray-900 rounded-3xl p-8 shadow-2xl">
            <h4 className="text-2xl font-semibold mb-4">Quick Info</h4>

            <div className="space-y-3 text-gray-300">
              <p>📍 Location: Mohali, Punjab, India</p>
              <p>💼 Available for freelance work</p>
              <p>🚀 Open to collaborations</p>
              <p>📧 mishra_vrindavan@rediffmail.com</p>
            </div>
          </div>
        </div>
      </section>

      {/* Projects */}
      <section id="projects" className="px-8 md:px-20 py-24 border-t border-gray-900">
        <div className="max-w-6xl mx-auto">
          <h3 className="text-4xl font-bold mb-14 text-center">Projects</h3>

          <div className="grid md:grid-cols-3 gap-8">
            {projects.map((project, index) => (
              <div
                key={index}
                className="bg-gray-900 rounded-3xl p-8 hover:-translate-y-2 transition duration-300 shadow-xl"
              >
                <div className="h-40 rounded-2xl bg-gradient-to-br from-gray-700 to-black mb-6" />

                <h4 className="text-2xl font-semibold mb-3">{project.title}</h4>

                <p className="text-gray-400 leading-7 mb-5">
                  {project.description}
                </p>

                <p className="text-sm text-gray-500 mb-6">
                  {project.tech}
                </p>

                <button className="px-5 py-2 rounded-xl border border-gray-700 hover:bg-white hover:text-black transition">
                  View Project
                </button>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Skills */}
      <section id="skills" className="px-8 md:px-20 py-24 border-t border-gray-900">
        <div className="max-w-5xl mx-auto text-center">
          <h3 className="text-4xl font-bold mb-14">Skills</h3>

          <div className="flex flex-wrap justify-center gap-4">
            {skills.map((skill, index) => (
              <div
                key={index}
                className="px-6 py-3 rounded-2xl bg-gray-900 border border-gray-800 hover:scale-105 transition"
              >
                {skill}
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Contact */}
      {/* Blog Section */}
      <section id="blog" className="px-8 md:px-20 py-24 border-t border-gray-900">
        <div className="max-w-5xl mx-auto">
          <h3 className="text-4xl font-bold mb-14 text-center">Finance & Treasury Insights</h3>

          <div className="grid md:grid-cols-3 gap-8">
            <div className="bg-gray-900 p-8 rounded-3xl shadow-xl">
              <h4 className="text-2xl font-semibold mb-4">AI in Treasury Management</h4>
              <p className="text-gray-400 leading-7">
                Exploring how AI is transforming forecasting, cash visibility, and treasury decision-making.
              </p>
            </div>

            <div className="bg-gray-900 p-8 rounded-3xl shadow-xl">
              <h4 className="text-2xl font-semibold mb-4">Global Liquidity Strategies</h4>
              <p className="text-gray-400 leading-7">
                Best practices for managing liquidity, working capital, and banking structures globally.
              </p>
            </div>

            <div className="bg-gray-900 p-8 rounded-3xl shadow-xl">
              <h4 className="text-2xl font-semibold mb-4">Treasury Transformation</h4>
              <p className="text-gray-400 leading-7">
                Insights into treasury automation, controls, and digital finance modernization.
              </p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" className="px-8 md:px-20 py-24 border-t border-gray-900">
        <div className="max-w-3xl mx-auto text-center">
          <h3 className="text-4xl font-bold mb-6">Contact Me</h3>

          <p className="text-gray-400 mb-10 text-lg">
            Interested in working together? Feel free to reach out.
          </p>

          <form className="space-y-6">
            <input
              type="text"
              placeholder="Your Name"
              className="w-full p-4 rounded-2xl bg-gray-900 border border-gray-800 outline-none"
            />

            <input
              type="email"
              placeholder="Your Email"
              className="w-full p-4 rounded-2xl bg-gray-900 border border-gray-800 outline-none"
            />

            <textarea
              placeholder="Your Message"
              rows="6"
              className="w-full p-4 rounded-2xl bg-gray-900 border border-gray-800 outline-none"
            />

            <button
              type="submit"
              className="px-8 py-4 rounded-2xl bg-white text-black font-semibold hover:scale-105 transition"
            >
              Send Message
            </button>
          </form>
        </div>
      </section>

      {/* Footer */}
      <footer className="border-t border-gray-900 py-8 text-center text-gray-500 text-sm">
        © 2026 Vrindavan Mishra. All rights reserved.
      </footer>
    </div>
  );
}
