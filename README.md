# eNatura — Case Natura

Protótipo estático de orientação de desenvolvimento profissional, preparado para publicação no GitHub Pages.

## Estrutura do repositório

```text
.
├── index.html                 # Estrutura e ponto de entrada da aplicação
├── assets/
│   ├── css/
│   │   └── styles.css         # Estilos e identidade visual
│   ├── js/
│   │   └── app.js             # Lógica, dados de demonstração e interações
│   └── vendor/
│       └── README.md          # Política de dependências externas
├── .github/
│   └── workflows/
│       └── pages.yml          # Validação e publicação no GitHub Pages
└── README.md
```

## Tecnologias

- HTML5 para a estrutura da interface.
- CSS3 para layout, responsividade e identidade visual.
- JavaScript puro (Vanilla JS) para regras de negócio e interações.
- `localStorage` para persistência local no navegador.
- GitHub Actions e GitHub Pages para validação e publicação.

**Frameworks:** a versão atual não depende de frameworks JavaScript ou bibliotecas externas. Essa escolha mantém o protótipo leve e simples de publicar. Caso uma biblioteca seja adotada futuramente, seus arquivos devem ficar em `assets/vendor/` ou ser gerenciados por um processo de build documentado.

## Funcionalidades

- CRUD de colaboradores, cursos, áreas e competências.
- Catálogo inicial com os sete cursos do case.
- Diagnóstico de objetivo, prazo, disponibilidade e autoavaliação.
- Recomendações ordenadas com justificativa pedagógica contextualizada.
- Planos de desenvolvimento por colaborador, com acompanhamento de progresso.

## Publicação

O workflow em `.github/workflows/pages.yml` valida o JavaScript e publica o HTML e a pasta `assets/` quando há push na branch `main`.

1. No GitHub, abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **GitHub Actions** como fonte.
3. Acompanhe a execução do workflow **Publicar eNatura no GitHub Pages** na aba **Actions**.
4. Aplicação: https://willrspaulino.github.io/natura/

## Limitações importantes

O orientador desta versão é um motor local de regras/heurísticas para demonstração, não uma integração com um LLM externo. O GitHub Pages não executa backend. Uma integração real com IA deve usar um serviço intermediário seguro; nunca coloque chaves de API no JavaScript público.

Os dados ficam no navegador do usuário e não são compartilhados entre dispositivos ou pessoas. Use dados fictícios na demonstração.
