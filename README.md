# eNatura — Case Natura

Protótipo estático de orientação de desenvolvimento profissional, preparado para publicação exclusiva no GitHub Pages.

## Funcionalidades
- CRUD de colaboradores, cursos, áreas e competências.
- Catálogo inicial com os sete cursos do case.
- Diagnóstico de objetivo, prazo, disponibilidade e autoavaliação.
- Recomendações ordenadas com justificativa pedagógica contextualizada.
- Persistência local via `localStorage`.

## Publicação
O workflow em `.github/workflows/pages.yml` publica automaticamente o conteúdo de `index.html` quando há push na branch `main`.

1. No GitHub, abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**? Não. Selecione **GitHub Actions** como fonte.
3. Aguarde a execução do workflow **Publicar eNatura no GitHub Pages** na aba **Actions**.
4. O endereço do projeto será https://willrspaulino.github.io/natura/.

## Limitações importantes
O orientador desta versão é um motor local de regras/heurísticas para demonstração, não uma integração com um LLM externo. O GitHub Pages não executa backend. Uma integração real com IA deve usar um serviço intermediário seguro; nunca coloque chaves de API no JavaScript público.

Os dados ficam no navegador do usuário e não são compartilhados entre dispositivos ou pessoas. Use dados fictícios na demonstração.
