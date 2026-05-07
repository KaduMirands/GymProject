# GymProject

Documentação do Projeto — SEJA MAIS
1. Visão Geral
O projeto SEJA MAIS é uma landing page voltada para:


saúde


estética


produtos fitness


cursos


mentoria


apresentação institucional


O site foi desenvolvido utilizando:


HTML5


Tailwind CSS


Font Awesome


AOS (Animate On Scroll)


O layout é totalmente responsivo e utiliza animações suaves para melhorar a experiência do usuário.

2. Tecnologias Utilizadas
HTML5
Estrutura principal do projeto.
Funções:


organização semântica


definição das seções


acessibilidade básica



Tailwind CSS
Framework CSS utilitário utilizado para estilização rápida.
CDN utilizada:
<script src="https://cdn.tailwindcss.com"></script>
Principais utilitários usados:
ClasseFunçãoflexLayout FlexboxgridLayout Gridbg-*Cor de fundotext-*Estilização de textorounded-*Bordas arredondadasshadow-*Sombrashover:*Efeitos hovertransitionAnimações suavespy-* / px-*Espaçamento

Font Awesome
Biblioteca de ícones.
CDN:
<link rel="stylesheet"href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
Ícones utilizados:


Facebook


Twitter


LinkedIn


Ícones de check


Ícones de estrela


Menu mobile



AOS — Animate On Scroll
Biblioteca responsável pelas animações ao rolar a página.
CDN:
<link href="https://unpkg.com/aos@2.3.4/dist/aos.css" rel="stylesheet">
<script src="https://unpkg.com/aos@2.3.4/dist/aos.js"></script>
Inicialização:
AOS.init({  delay: 200,  duration: 1200,  once: false,});
Animações utilizadas:
AnimaçãoUsofade-inHerofade-rightTextos/imagensfade-leftTextos/imagensflip-rightCards profissionaiszoom-inProdutosfade-upCursos

3. Estrutura Geral do Projeto
Estrutura principal
<body><nav>...</nav><main>  Hero  About  Sobre Nós  Profissionais  Produtos  Cursos  Contato</main><footer>...</footer><script>...</script></body>

4. Navbar
Objetivo
Menu principal responsivo.
Funcionalidades


Logo


Redes sociais


Menu mobile


Responsividade
No mobile:


menu hamburguer aparece


No desktop:


menu horizontal


Função JavaScript
function toggleNavbar(collapseID) {  document.getElementById(collapseID)  .classList.toggle('hidden');  document.getElementById(collapseID)  .classList.toggle('block');}
Objetivo:
abrir/fechar o menu mobile.

5. Hero Section
Objetivo
Primeira seção de impacto visual.
Componentes


imagem de fundo


overlay escuro


título principal


subtítulo


Estrutura visual
background-imageoverlay pretotexto centralizado
Classes importantes
ClasseFunçãobg-covercobre toda áreabg-topposicionamento imagemopacity-75overlaytext-5xltítulo grande

6. About Section
Objetivo
Apresentar a proposta da empresa.
Estrutura


imagem lateral


texto institucional


Layout
flex flex-wrap
Responsividade
DesktopMobileimagem lado esquerdoempilhadotexto lado direitoabaixo

7. Sobre Nós — Sistema de Integração
Objetivo
Explicar o funcionamento da plataforma.
Destaques


gradiente de fundo


estatísticas


imagem decorativa


foco em marketing


Componentes
Estatísticas
+R$50.0008 anos100%
Imagem decorativa
Utiliza:


absolute


opacity


rounded-3xl


para criar profundidade visual.

8. Sessão de Profissionais
Objetivo
Apresentar os especialistas.
Estrutura dos cards
Cada card possui:


imagem


nome


cargo/especialidade


animação


hover effect


Hover
hover:-translate-y-2transition duration-300
Resultado:
o card “flutua” ao passar o mouse.

9. Sessão de Produtos
Objetivo
Venda de suplementos.
Produtos apresentados
ProdutoValorWhey ProteinR$149,90CreatinaR$89,90Pré-TreinoR$119,90
Estrutura dos cards
Cada produto contém:


imagem


descrição


preço


botão comprar


Efeito visual
hover:scale-105
Resultado:
zoom suave no card.

10. Sessão de Cursos
Objetivo
Venda de cursos premium.
Layout Diferenciado
Diferente dos produtos:


fundo escuro


gradientes


destaque premium


blur decorativo


Estrutura dos cursos
Curso 1
Hipertrofia Extrema
Curso 2
Nutrição Anabólica
Curso 3
Consultoria PRO

Componentes dos cards


badge


título


descrição


benefícios


preço


botão



11. Footer
Objetivo
Encerramento do site.
Componentes


redes sociais


copyright


texto institucional



12. Responsividade
O site utiliza:


flex


grid


breakpoints md:


breakpoints lg:


Exemplo
md:w-4/12
Significado
TelaLarguraMobile100%Desktop33%

13. Organização Visual
Paleta principal
CorUsoPretoFundo premiumBrancoContrasteOrange-500DestaquesGrayTextos secundários

14. Melhorias Futuras Recomendadas
Funcionalidades
Backend


login


cadastro


pagamentos


Integrações


Stripe


Pix


WhatsApp


Segurança


autenticação


validação de formulários


SEO


meta description


Open Graph


sitemap


Performance


otimização de imagens


lazy loading


minificação



15. Estrutura Final do Projeto
Projeto SEJA MAIS│├── Navbar├── Hero├── About├── Sobre Nós├── Profissionais├── Produtos├── Cursos├── Contato├── Footer└── Scripts JS

16. Conclusão
O projeto apresenta:


design moderno


visual fitness/premium


boa responsividade


animações suaves


organização limpa


excelente base para evolução futura


A arquitetura atual permite expansão fácil para:


e-commerce


plataforma de cursos


área de membros


sistema de assinaturas


painel administrativo 


integração com APIs externas

