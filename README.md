<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Portfólio Profissional | Antonia Adrielly Sousa Nogueira</title>
  <style>
    :root {
      --bg: #f7f9fc;
      --surface: #ffffff;
      --primary: #1f4e79;
      --primary-dark: #163754;
      --accent: #d4a017;
      --text: #1f2937;
      --muted: #6b7280;
      --border: #e5e7eb;
      --shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
      --radius: 18px;
      --max-width: 1100px;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background: linear-gradient(180deg, #eef4fb 0%, var(--bg) 100%);
      color: var(--text);
      line-height: 1.6;
    }

    img {
      max-width: 100%;
      display: block;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    .container {
      width: min(92%, var(--max-width));
      margin: 0 auto;
    }

    header {
      background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
      color: white;
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: 0 4px 18px rgba(0, 0, 0, 0.12);
    }

    .nav {
      min-height: 78px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      flex-wrap: wrap;
      padding: 1rem 0;
    }

    .logo {
      font-size: 1.1rem;
      font-weight: 700;
      letter-spacing: 0.3px;
    }

    .menu {
      display: flex;
      list-style: none;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .menu a {
      padding: 0.65rem 0.95rem;
      border-radius: 999px;
      transition: 0.25s ease;
      font-weight: 600;
      font-size: 0.95rem;
    }

    .menu a:hover {
      background: rgba(255, 255, 255, 0.14);
    }

    .hero {
      padding: 4.5rem 0 3rem;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 2rem;
      align-items: center;
    }

    .hero-text h1 {
      font-size: clamp(2rem, 4vw, 3.4rem);
      line-height: 1.15;
      margin-bottom: 1rem;
      color: var(--primary-dark);
    }

    .hero-text p {
      font-size: 1.05rem;
      color: var(--muted);
      margin-bottom: 1.4rem;
    }

    .badges {
      display: flex;
      gap: 0.75rem;
      flex-wrap: wrap;
      margin-bottom: 1.5rem;
    }

    .badge {
      background: white;
      border: 1px solid var(--border);
      color: var(--primary-dark);
      padding: 0.55rem 0.9rem;
      border-radius: 999px;
      font-size: 0.9rem;
      font-weight: 700;
      box-shadow: 0 8px 18px rgba(0, 0, 0, 0.04);
    }

    .buttons {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-block;
      padding: 0.9rem 1.35rem;
      border-radius: 12px;
      font-weight: 700;
      transition: 0.25s ease;
    }

    .btn-primary {
      background: var(--primary);
      color: white;
    }

    .btn-primary:hover {
      background: var(--primary-dark);
      transform: translateY(-2px);
    }

    .btn-outline {
      border: 2px solid var(--primary);
      color: var(--primary);
      background: transparent;
    }

    .btn-outline:hover {
      background: var(--primary);
      color: white;
    }

    .hero-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 1.7rem;
      box-shadow: var(--shadow);
    }

    .hero-card h2 {
      font-size: 1.2rem;
      color: var(--primary-dark);
      margin-bottom: 1rem;
    }

    .hero-card ul {
      list-style: none;
      display: grid;
      gap: 0.85rem;
    }

    .hero-card li {
      border-bottom: 1px solid var(--border);
      padding-bottom: 0.75rem;
    }

    .hero-card li:last-child {
      border-bottom: none;
      padding-bottom: 0;
    }

    section {
      padding: 2.5rem 0 4rem;
    }

    .section-title {
      font-size: clamp(1.6rem, 3vw, 2.4rem);
      color: var(--primary-dark);
      margin-bottom: 0.8rem;
    }

    .section-subtitle {
      color: var(--muted);
      max-width: 760px;
      margin-bottom: 2rem;
    }

    .about-grid {
      display: grid;
      grid-template-columns: 1.3fr 0.7fr;
      gap: 1.5rem;
    }

    .card {
      background: var(--surface);
      border-radius: var(--radius);
      padding: 1.6rem;
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
    }

    .card h3 {
      color: var(--primary);
      margin-bottom: 1rem;
      font-size: 1.15rem;
    }

    .card p + p {
      margin-top: 1rem;
    }

    .info-list {
      list-style: none;
      display: grid;
      gap: 0.8rem;
    }

    .info-list li {
      background: #f8fafc;
      border: 1px solid var(--border);
      padding: 0.9rem;
      border-radius: 12px;
    }

    .info-label {
      display: block;
      font-size: 0.82rem;
      color: var(--muted);
      margin-bottom: 0.25rem;
      text-transform: uppercase;
      letter-spacing: 0.4px;
    }

    .projects-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      flex-wrap: wrap;
      margin-bottom: 1.5rem;
    }

    .project-count {
      font-weight: 700;
      color: var(--primary);
      background: #eaf2fb;
      padding: 0.65rem 0.95rem;
      border-radius: 999px;
    }

    .projects-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1.4rem;
    }

    .project-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 1.4rem;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      gap: 1rem;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .project-card:hover {
      transform: translateY(-6px);
      box-shadow: 0 14px 30px rgba(0, 0, 0, 0.12);
    }

    .project-tag {
      align-self: flex-start;
      background: #fff6dc;
      color: #8a6510;
      font-size: 0.82rem;
      font-weight: 700;
      padding: 0.45rem 0.75rem;
      border-radius: 999px;
    }

    .project-card h3 {
      color: var(--primary-dark);
      font-size: 1.15rem;
      line-height: 1.35;
    }

    .project-card p {
      color: var(--muted);
      font-size: 0.96rem;
      flex-grow: 1;
    }

    .project-meta {
      display: flex;
      justify-content: space-between;
      gap: 1rem;
      flex-wrap: wrap;
      color: var(--muted);
      font-size: 0.88rem;
      border-top: 1px solid var(--border);
      padding-top: 0.85rem;
    }

    footer {
      background: var(--primary-dark);
      color: white;
      padding: 2rem 0;
      margin-top: 2rem;
    }

    .footer-content {
      display: flex;
      justify-content: space-between;
      gap: 1rem;
      flex-wrap: wrap;
      align-items: center;
    }

    .footer-content p {
      color: rgba(255, 255, 255, 0.88);
    }

    @media (max-width: 900px) {
      .hero-grid,
      .about-grid,
      .projects-grid {
        grid-template-columns: 1fr;
      }

      .hero {
        padding-top: 3rem;
      }
    }

    @media (max-width: 600px) {
      .nav {
        justify-content: center;
      }

      .logo {
        text-align: center;
        width: 100%;
      }

      .menu {
        justify-content: center;
      }

      .hero-card,
      .card,
      .project-card {
        padding: 1.2rem;
      }

      .buttons {
        flex-direction: column;
      }

      .btn {
        text-align: center;
        width: 100%;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <a href="#inicio" class="logo">Adrielly Nogueira | Portfólio</a>
      <nav>
        <ul class="menu">
          <li><a href="#inicio">Início</a></li>
          <li><a href="#sobre">Sobre mim</a></li>
          <li><a href="#projetos">Meus Projetos</a></li>
          <li><a href="#contato">Contato</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero" id="inicio">
      <div class="container hero-grid">
        <div class="hero-text">
          <h1>Antonia Adrielly Sousa Nogueira</h1>
          <p>
            Enfermeira, musicista, agente cultural e estudante de Tecnologia em Sistemas para Internet.
            Um perfil profissional multidisciplinar, com experiência em saúde, gestão pública, cultura e tecnologia.
          </p>

          <div class="badges">
            <span class="badge">Enfermagem</span>
            <span class="badge">Urgência e Emergência</span>
            <span class="badge">Cultura e Música</span>
            <span class="badge">Tecnologia</span>
          </div>

          <div class="buttons">
            <a href="#projetos" class="btn btn-primary">Ver projetos</a>
            <a href="#contato" class="btn btn-outline">Entrar em contato</a>
          </div>
        </div>

        <aside class="hero-card">
          <h2>Destaques Profissionais</h2>
          <ul>
            <li><strong>Formação:</strong> Bacharelado em Enfermagem e pós-graduações na área da saúde.</li>
            <li><strong>Experiência:</strong> Atuação em urgência e emergência, epidemiologia e gestão em saúde.</li>
            <li><strong>Trajetória cultural:</strong> 18 anos de vivência como instrumentista e participação em projetos artísticos.</li>
            <li><strong>Tecnologia:</strong> Graduanda em Sistemas para Internet, com base em HTML, CSS e JavaScript.</li>
          </ul>
        </aside>
      </div>
    </section>

    <section id="sobre">
      <div class="container">
        <h2 class="section-title">Sobre mim</h2>
        <p class="section-subtitle">
          Sou uma profissional com trajetória construída entre a saúde, a cultura e a tecnologia. Minha formação e minhas experiências mostram versatilidade, compromisso e facilidade para atuar em diferentes contextos.
        </p>

        <div class="about-grid">
          $1
            <p>
              Graduada em Enfermagem pela Universidade Estadual do Piauí, com especialização em Urgência e Emergência e em Práticas Integrativas e Complementares em Saúde. Também sou graduanda em Tecnologia em Sistemas para Internet, ampliando minha atuação para a área digital.
            </p>
            <p>
              Na área da saúde, atuei em urgência e emergência, clínica médica, enfrentamento à COVID-19, gestão de serviços de saúde e epidemiologia. Essas experiências fortaleceram minhas habilidades de liderança, organização, trabalho em equipe e tomada de decisão.
            </p>
            <p>
              Paralelamente, desenvolvi uma forte atuação cultural como saxofonista e agente cultural, participando de bandas, eventos artísticos e iniciativas locais de valorização da cultura, como o Luau Cultural e a Banda Flor do Tempo.
            </p>
            <p>
              Aos 12 anos, em Altos (PI), Adrielly Nogueira encontrou no saxofone a sua voz. Iniciou sua trajetória musical no projeto Banda de Fanfarra Chiquinho Cazuza, mostrando desde cedo o impacto do incentivo cultural na formação da juventude. Sua caminhada, iniciada em 2005, evoluiu de apresentações em festejos religiosos para a criação de movimentos culturais relevantes no município, como o Luau Cultural e a Banda Flor do Tempo.
            </p>
            <p>
              Sua trajetória é marcada pela dualidade entre saúde e arte: nos hospitais, exerce a enfermagem; nos palcos, expressa resistência, sensibilidade e talento por meio da música. Como integrante da Orquestra Rosa dos Ventos, passa a compor um marco histórico para o Piauí, integrando a primeira orquestra formada apenas por mulheres no estado. Sua história representa um convite ao resgate das raízes culturais e à ocupação de espaços por mulheres que transformam a sociedade através da música.
            </p>
          $3

          <aside class="card">
            <h3>Informações principais</h3>
            <ul class="info-list">
              <li>
                <span class="info-label">Nome</span>
                Antonia Adrielly Sousa Nogueira
              </li>
              <li>
                <span class="info-label">Telefone</span>
                (86) 99436-1919
              </li>
              <li>
                <span class="info-label">E-mail</span>
                adriellynogueira5@gmail.com
              </li>
              <li>
                <span class="info-label">Áreas de atuação</span>
                Enfermagem, cultura, música e tecnologia
              </li>
              <li>
                <span class="info-label">Cidade de referência</span>
                Altos - PI
              </li>
            </ul>
          </aside>
        </div>
      </div>
    </section>

    <section id="projetos">
      <div class="container">
        <div class="projects-header">
          <div>
            <h2 class="section-title">Meus Projetos</h2>
            <p class="section-subtitle">
              Os projetos abaixo são renderizados dinamicamente com JavaScript a partir de um array de objetos.
            </p>
          </div>
          <div class="project-count" id="projectCount">0 projetos</div>
        </div>

        <div class="projects-grid" id="projectsContainer"></div>
      </div>
    </section>
  </main>

  <footer id="contato">
    <div class="container footer-content">
      <div>
        <strong>Antonia Adrielly Sousa Nogueira</strong>
        <p>Portfólio profissional desenvolvido com HTML5, CSS3 e JavaScript.</p>
      </div>
      <div>
        <p>E-mail: adriellynogueira5@gmail.com</p>
        <p>Telefone: (86) 99436-1919</p>
      </div>
    </div>
  </footer>

  <script>
    const projetos = [
      {
        titulo: "Atuação em Urgência e Emergência",
        categoria: "Saúde",
        descricao:
          "Experiência profissional no Instituto de Saúde José Gil Barbosa, com atuação em urgência, emergência e clínica médica, desenvolvendo assistência direta ao paciente e organização do fluxo de atendimento.",
        periodo: "2018 a 2020",
        destaque: "Assistência hospitalar"
      },
      {
        titulo: "Equipe de Combate à COVID-19",
        categoria: "Saúde Pública",
        descricao:
          "Atuação no município de Pau D’arco do Piauí com busca ativa, triagem e cuidados a pacientes acometidos pela COVID-19, contribuindo para ações estratégicas de enfrentamento no período pandêmico.",
        periodo: "2020 a 2022",
        destaque: "Resposta em saúde"
      },
      {
        titulo: "Gestão em Saúde Pública",
        categoria: "Gestão",
        descricao:
          "Exercício da função de assessora especial da Secretaria Municipal de Saúde, com foco em gerenciamento de serviços de saúde, apoio técnico e organização administrativa.",
        periodo: "2022 a 2023",
        destaque: "Liderança e gestão"
      },
      {
        titulo: "Atuação em Epidemiologia",
        categoria: "Saúde",
        descricao:
          "Desenvolvimento de atividades ligadas à vigilância e epidemiologia no município de Pau D’arco do Piauí, com acompanhamento de indicadores e apoio às ações de saúde pública.",
        periodo: "2023 a 2025",
        destaque: "Vigilância em saúde"
      },
      {
        titulo: "Luau Cultural",
        categoria: "Cultura",
        descricao:
          "Projeto cultural idealizado com amigos para promover música, poesia, histórias locais e debates sociais em Altos-PI. O evento realizou mais de 27 edições, fortalecendo o cenário cultural do município.",
        periodo: "2016 a 2018",
        destaque: "Produção cultural"
      },
      {
        titulo: "Banda Flor do Tempo",
        categoria: "Música",
        descricao:
          "Participação em banda de proposta nordestina e repertório autoral, com apresentações em eventos públicos, restaurantes, aniversários e espaços culturais, valorizando a música regional e a MPB.",
        periodo: "2017 em diante",
        destaque: "Performance musical"
      }
    ];

    const projectsContainer = document.getElementById('projectsContainer');
    const projectCount = document.getElementById('projectCount');

    function renderizarProjetos() {
      projectsContainer.innerHTML = '';

      projetos.forEach((projeto) => {
        const card = document.createElement('article');
        card.className = 'project-card';

        card.innerHTML = `
          <span class="project-tag">${projeto.categoria}</span>
          <h3>${projeto.titulo}</h3>
          <p>${projeto.descricao}</p>
          <div class="project-meta">
            <span><strong>Período:</strong> ${projeto.periodo}</span>
            <span><strong>Foco:</strong> ${projeto.destaque}</span>
          </div>
        `;

        projectsContainer.appendChild(card);
      });

      projectCount.textContent = `${projetos.length} projetos`;
    }

    renderizarProjetos();
  </script>
</body>
</html>
