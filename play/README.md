# eNatura Play

Aplicação demonstrativa independente de gamificação para aprendizagem e desenvolvimento contínuo.

## Acesso

Após a publicação do GitHub Pages:

- eNatura Play: https://willrspaulino.github.io/natura/play/
- Aplicação principal eNatura: https://willrspaulino.github.io/natura/

## Funcionalidades

- Dashboard de evolução com pontos, nível e progresso.
- Missões de aprendizagem, exploração, aplicação e colaboração.
- Pontuação concedida uma única vez por missão.
- Medalhas e conquistas desbloqueadas automaticamente.
- Jornada de níveis: Semente, Broto, Árvore, Floresta e Guardião da evolução.
- Comunidade com ranking demonstrativo e participantes fictícios.
- Gestão local para criar e excluir missões personalizadas.
- Persistência independente via localStorage.

## Arquitetura e isolamento

O eNatura Play é uma aplicação estática em HTML, CSS e JavaScript puro. Seus dados usam a chave `enatura-play-demo-v1` no localStorage e não leem nem alteram a chave utilizada pelo eNatura original.

Estrutura:

```text
play/
├── index.html
├── README.md
└── assets/
    ├── css/
    │   └── play.css
    └── js/
        └── play.js
```

## Limitações do protótipo

- Dados armazenados somente no navegador atual.
- Ranking e participantes são fictícios e servem para demonstrar a experiência.
- Conclusões de missões são simuladas localmente; não existe integração com LMS/LXP.
- Não há autenticação, backend ou sincronização entre colaboradores.
- Pontuação e regras são demonstrativas e devem ser validadas com usuários antes de qualquer implantação real.

## Próximas evoluções possíveis

1. Integração com LMS/LXP para reconhecer eventos reais de aprendizagem.
2. Backend e autenticação corporativa para sincronizar conquistas.
3. Missões configuráveis por competências e planos individuais.
4. Regras de governança, acessibilidade e privacidade.
5. Indicadores de aplicação prática e evolução de competências.
