# UI — aplicação web e experiência do usuário

<a id="u-01"></a>
## U-01 · Produto e cobertura de fluxos

- Fornecer aplicação estática client-side com design profissional, elegante, delicado, organizado, segmentado e sem poluição visual. Expor controles intuitivos para geração, conversão e validação do [segredo-mestre](fundamentos.md#f-02), [compartilhamento e recuperação](fundamentos.md#f-07), [senhas](fundamentos.md#f-09) e [artefatos externos](fundamentos.md#f-10). Incluir parâmetros, alfabeto, CROP, formatos, modalidades de entropia, perfil, idioma, índices e lotes conforme aplicáveis. Gestão técnica de memória dispensa controles de usuário.
- A UI web deste repositório DEVE disponibilizar todos os fluxos de [F-02](fundamentos.md#f-02) para 30 e 40 palavras. Outras interfaces consumidoras PODEM expor um perfil ou ambos, conforme decisão de seus desenvolvedores e os contratos publicados.
- Usar a identificação de perfil e versão fornecida pelo Núcleo por meio de suas [interfaces públicas](nucleo.md#n-09). Com identificação inequívoca, exibir o perfil identificado e prosseguir sem pedir seleção ou confirmação adicional. Quando o Núcleo indicar que falta informação, exibir apenas o campo necessário, incluindo a escolha entre **30 e 40 palavras** na geração em que os dados não determinam o perfil. Entrada inválida, incompleta ou conflitante exige orientação de correção, sem oferecer escolha de perfil como substituto para validação. Reavaliar a identificação quando a entrada mudar. Apresentar resultados, garantias e erros do Núcleo. Para geração interativa, aplicar a responsabilidade do consumidor de [N-03](nucleo.md#n-03).

<a id="u-02"></a>
## U-02 · Prototipagem visual obrigatória

- Concluir e aprovar o protótipo antes de iniciar a implementação efetiva do frontend. A prototipagem DEVE permitir avaliar fluxo, organização e coerência da interface antes de adotar soluções de implementação. PODE usar interação simulada e dados exclusivamente sintéticos. Escolher ferramentas e nível de fidelidade suficientes para avaliar os critérios a seguir.
- **Concepção.** Mapear tarefas, fluxos, navegação, formulários, componentes e estados de [U-01](#u-01) e [U-03](#u-03), incluindo primeiro uso, estados vazios, carregamento, validação, erros, resultados, cancelamento e situações excepcionais aplicáveis. Identificar requisitos relevantes e pontos de interação com os contratos públicos.
- **Representação e revisão.** Produzir telas ou protótipo navegável com formulários, componentes, transições e comportamento em larguras representativas dos ambientes previstos. Registrar identidade visual, hierarquia, iconização, tipografia, cores e regras de consistência. Cobrir o percurso completo de cada tarefa prevista e representar as variações de estado que mudem as ações ou o significado do resultado.
- **Aceitação.** Entregar mapa de fluxos e estados, artefatos visuais revisáveis e registro de avaliação. Fixar antes da avaliação os cenários, as larguras e os critérios observáveis de legibilidade e contraste. Demonstrar que cada tarefa tem entrada, sequência, resultado e estados de falha identificáveis, que os controles essenciais permanecem acessíveis nas larguras previstas, que foco e estados são distinguíveis sem depender apenas de cor, que componentes equivalentes mantêm padrões coerentes e que os fluxos respeitam os contratos públicos e o sigilo aplicável.
- Registrar evidências, achados e correções. A etapa só termina com os critérios atendidos, as lacunas que impeçam a implementação fiel resolvidas e a aprovação explícita da versão avaliada pelo responsável do projeto ou seu designado. Registrar a decisão e a versão do protótipo como base do frontend. Mudança visual que afete os critérios exige reavaliar o trecho afetado. A aprovação visual não substitui a verificação da implementação.

<a id="u-03"></a>
## U-03 · Interação, responsividade e proteção na apresentação

- Priorizar ícones, textos breves e hierarquia visual clara, preservando acessibilidade e compreensão por leigos. Exibir estados, validações, erros e avisos compreensíveis. Operações longas DEVEM preservar a responsividade com worker, divisão do trabalho ou solução superior, com estado ou progresso e cancelamento quando aplicável. Distinguir falha, cancelamento e resultados parciais na apresentação.
- Aplicar [F-04](fundamentos.md#f-04) também ao renderizar conteúdo importado e [F-05](fundamentos.md#f-05) a campos, workers, cópia, exportação e descarte em falha ou cancelamento. Aplicar políticas de conteúdo e isolamento compatíveis com hospedagem, WASM e operação offline.

<a id="u-04"></a>
## U-04 · Tecnologias e navegadores

- Usar HTML, TypeScript e SCSS, com estilos e componentes reutilizáveis. PREFERIR `.tsx` e Preact se complexidade e reutilização justificarem. Vite com Preact PODE ser adotado. Font Awesome, equivalentes e bibliotecas de componentes são opcionais mediante benefício demonstrável.
- Aplicar a JavaScript/TypeScript a política **ESNext − 2 anos**, com alvo correspondente à edição ECMAScript do ano de lançamento menos dois (ES2024 para 2026). Declarar matriz verificável, priorizando Chrome, Edge, Firefox e Safari. Verificar separadamente sintaxe, APIs e WASM nos ambientes efetivos. Fixar versões mínimas de navegador com evidência de suporte, sem presumir disponibilidade futura ou uniforme.

<a id="u-05"></a>
## U-05 · Ajuda contextual e links

- Integrar documentação acessível e contextual aos fluxos de [U-01](#u-01), incluindo finalidade, quando usar, conceitos, opções, parâmetros, resultados, limitações, segurança, validações e erros. Apresentar em linguagem clara a diferença de capacidade entre os perfis, a garantia efetivamente reportada em [N-03](nucleo.md#n-03) e a distinção de [F-03](fundamentos.md#f-03), inclusive nos fluxos multirrede e de contribuição interativa. Orientar a memorização de [F-02](fundamentos.md#f-02) e a recuperação confiável de [F-07](fundamentos.md#f-07).
- Disponibilizar links acessíveis ao repositório oficial no GitHub e às respectivas Releases, centralizados e obtidos do repositório real, conforme [F-05](fundamentos.md#f-05).
