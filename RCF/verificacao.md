# Verificação e bloqueios de entrega

<a id="v-01"></a>
## V-01 · Testes automatizados e evidência

Implementar e manter testes automatizados para cada funcionalidade e recurso na extensão técnica e razoavelmente viável. Selecionar métodos proporcionais ao risco e ao comportamento, sem impor categorias inaplicáveis ou ferramentas arbitrárias. A suíte DEVE incluir testes unitários, de integração, de propriedades, de regressão, negativos e de fronteira.

- **Correção, precisão e funcionamento.** Verificar resultados esperados, determinismo, integridade, consistência, contratos, operações comuns, integrações e fluxos completos.
- **Robustez e segurança.** Exercitar entradas inválidas, limites, casos extremos, usos incomuns, falhas e condições excepcionais, verificando [F-06](fundamentos.md#f-06) e as propriedades, restrições e garantias de segurança aplicáveis.
- **Desempenho e responsividade.** Medir tempo, consumo de recursos e escalabilidade em cargas representativas. Detectar bloqueios, travamentos, congelamentos e degradação da interação, especialmente nos fluxos da UI com WASM. Definir critérios de aceitação mensuráveis para ambiente e carga.
- **Detecção proativa.** Procurar regressões, comportamentos inesperados e defeitos potenciais. Empregar fuzzing, testes de estresse e benchmarks quando pertinentes.

Manter os testes sincronizados com implementação e contratos, executáveis de forma reproduzível e capazes de detectar regressões. Registrar insumos e condições para reproduzir falhas. Detectar falsos positivos e negativos na validação e nas declarações de sucesso. Justificar lacunas de automação e registrar a evidência complementar aplicável. Cobertura quantitativa isolada não comprova qualidade ou suficiência.

<a id="v-02"></a>
## V-02 · Evidência mínima por área

Antes de declarar a implementação concluída ou publicar um perfil, resolver as pendências materiais aplicáveis e demonstrar os critérios abaixo com evidência reproduzível, conforme [F-01](fundamentos.md#f-01). Aplicar a verificação de ponta a ponta a ambos os perfis fundacionais, incluindo todas as interfaces públicas e os fluxos da UI web.

| Área | Evidência mínima de aceitação |
|---|---|
| [Mnemônico e seed](nucleo.md#n-01) | Wordlist, licença e digest verificados. Vetores de ida e volta para zero, máximo, zeros iniciais, repetições, ordem e fronteiras. Preservação do espaço completo. Inferência pela contagem exata de palavras e pela largura canônica da seed, inclusive após decodificação. Testar versões estruturalmente ambíguas, conflitos com perfil declarado, tamanhos e valores fora do contrato, codificações inválidas, ambiguidades de envelope, campos duplicados e corrupção detectável. |
| [Entropia](nucleo.md#n-03) | Evidência de fonte, independência, condicionamento e min-entropia da saída por target, modalidade e perfil. Amostragem sem viés sob as hipóteses declaradas. Identificação pela coleta física concluída e tratamento de coleta incompleta ou incompatível com o perfil explicitado. Testes de indisponibilidade, permissão negada, mudança de API, limite de tentativas, alternativa segura, falha sem fonte adequada, ausência de downgrade silencioso e recuperação sem aleatoriedade. Validação da garantia reportada. |
| [SSS](nucleo.md#n-04) | Vetores e todos os quóruns em conjuntos pequenos, com amostragem fundamentada nos demais. Identificação pelos fragmentos, reconstrução exata e independente da ordem, insuficiência, duplicatas, mistura de perfis ou conjuntos, adulteração detectável, inconsistência com excedentes, limites de detecção no limiar, parâmetros extremos, nova aleatoriedade e análise de vazamento. |
| [KDF](nucleo.md#n-07) e [senhas](fundamentos.md#f-09) | Vetores da primitiva e do contrato completo, verificação independente, separação de domínios entre perfis inclusive com chaves HMAC equivalentes após preenchimento, fronteiras de contador, expansão e rejeição. Individual e lote equivalentes, acesso direto a índice elevado, repetibilidade, composição e ordem do alfabeto padrão, Unicode, ausência de viés evitável, comprimento máximo exato por perfil, CROP como prefixo e casos de erro. Interpretar colisões conforme [F-08](fundamentos.md#f-08). |
| [Seeds e mnemônicos externos](nucleo.md#n-08) | Vetores oficiais quando existentes e vetores completos por perfil com verificação independente. Conformidade de entropia de entrada, comprimento, wordlist, idioma, checksum, normalização e correspondência seed/mnemônico, incluindo os dois idiomas obrigatórios de BIP-39. Acesso direto, lote, separação de domínios, rejeição de parâmetros ambíguos, testes cruzados no destino declarado e reprodução legada. Testes de importação nas carteiras de referência com mnemônicos sintéticos e registro da versão, dos parâmetros e dos idiomas testados por carteira. |
| [Multitarget](nucleo.md#n-09) | Mesmos vetores byte a byte no WASM e nas bibliotecas nativas suportadas. ABI e ownership, limites e falhas de recursos, precisão arbitrária nas fronteiras e equivalência mono/multithread. |
| [Compatibilidade](fundamentos.md#f-11) | Vetores históricos preservados. Leitura, recuperação e derivação legadas. Casos de ambiguidade, migração e downgrade verificados conforme o contrato. |
| [Segurança](fundamentos.md#f-04) e [UI](ui.md#u-03) | Revisão criptográfica independente antes de recomendar uso em produção. Exercitar casos malformados e aplicar [V-01](#v-01). Verificar operação offline, ausência de exfiltração e persistência indevida, gestão de segredos, responsividade, cancelamento, acessibilidade, mensagens, documentação contextual e links reais. Testar a escolha quando faltar identificação, a ausência de campo ou confirmação extra com entrada inequívoca e a reavaliação após editar ou substituir a entrada. Verificar a conformidade da implementação com os fluxos e critérios do [protótipo aprovado](ui.md#u-02). |
| [Separação Núcleo/UI](repositorio.md#r-01) | Evidência de compilação e testes isolados conforme o contrato de separação. Registrar entradas e comandos de modo que a verificação possa ser repetida após a extração. |
| [Distribuição](repositorio.md#r-04) | CI aprovado por target, build limpo e verificável, dependências e recursos necessários, procedência e integridade dos artefatos, documentação de integração, Pages via Actions e Releases correspondentes. |

É PROIBIDO inferir auditoria, segurança formal, interoperabilidade ou entropia comprovada apenas da compilação ou dos testes. Registrar decisões, fontes, vetores, riscos residuais, evidências e pendências com rastreabilidade. Cada decisão que altere derivação ou interpretação DEVE integrar o contrato e os vetores da versão antes da publicação.

<a id="v-03"></a>
## V-03 · Integridade documental

Revisar cada alteração normativa contra a versão anterior e verificar a preservação de requisitos, restrições e exceções. Conferir unicidade das definições conforme [F-01](fundamentos.md#f-01), escopo das especializações, destino das referências, ausência de dependências circulares e atualização do índice e das pendências. A revisão de arquitetura DEVE verificar a viabilidade de [R-01](repositorio.md#r-01) e a precedência de [U-02](ui.md#u-02).
