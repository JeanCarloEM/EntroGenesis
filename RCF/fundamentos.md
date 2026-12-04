# Núcleo — conceitos e fundamentos

<a id="f-01"></a>
## F-01 · Autoridade, precedência e evolução normativa

**DEVE**, **NÃO DEVE**, **É PROIBIDO** e instruções no imperativo estabelecem requisitos. **PODE** indica permissão. **PREFERIR** admite alternativa tecnicamente superior e fundamentada.

- Os fundamentos prevalecem sobre as especializações. Cada módulo tem autoridade no domínio indicado no índice e DEVE aplicar os contratos dos quais depende. Uma exceção só PODE especializar uma norma no alcance que ela autorizar, em conformidade com [F-11](#f-11). Divergências DEVEM ser resolvidas com justificativa rastreável antes de congelar o contrato afetado.
- Manter cada regra ou conceito compartilhado em um único microconceito canônico com identificador e âncora estáveis. Cada unidade DEVE reunir uma responsabilidade normativa coesa e fornecer o contexto necessário à aplicação. Especializações DEVEM referenciar essa unidade e enunciar apenas condições, parâmetros ou exceções do próprio domínio. Atualizar as referências e especializações afetadas junto com qualquer mudança na definição. Evitar vinculações desnecessárias, fragmentação e dependências normativas circulares.
- Inspecionar repositório, contratos, versões, testes, dependências e artefatos existentes antes de implementar ou modificar. Resolver lacunas sem presumir fatos, reabrir decisões consolidadas por preferência ou preencher questões materiais com defaults arbitrários.
- Justificar, testar e congelar as especificações delegadas com o contrato correspondente. Apresentar questões materiais fora da delegação ao responsável com alternativas, consequências e recomendação fundamentada. Mudanças de escopo ou de requisitos e impactos materiais ainda não autorizados nos contratos, na segurança ou na interoperabilidade exigem decisão explícita antes do congelamento. Trabalho preparatório PODE prosseguir sem antecipar essas decisões.

<a id="f-02"></a>
## F-02 · Segredo-mestre

- Os dois perfis fundacionais usam a mesma wordlist longa oficial da EFF para Diceware, de **7.776 entradas**. O **mnemônico** é a sequência ordenada de **exatamente 30 ou exatamente 40 palavras**, conforme o perfil. A **seed** é sua representação binária canônica, integral e reversível. O Núcleo DEVE gerar e validar o par e converter nos dois sentidos dentro do perfil de origem, preservando ordem, repetições e zeros iniciais. Ambos exigem a mesma custódia. Senhas, chaves derivadas e hashes possuem contratos próprios.
- O Núcleo DEVE oferecer a ambos os perfis todas as operações do segredo-mestre, incluindo importação, exportação, recuperação por Shamir ([F-07](#f-07)) e derivação de senhas e artefatos externos, individualmente e em lote quando aplicável. Os perfis têm identidades distintas sob [F-11](#f-11) e DEVEM compartilhar funções, algoritmos e cálculos comuns, parametrizados pelas diferenças de contrato. É PROIBIDO truncar, completar ou reinterpretar um segredo para mudar de perfil. SSS, integridade e versionamento NÃO DEVEM acrescentar palavras obrigatórias à memorização. BIP-39 e SLIP-39 aplicam-se somente no escopo autorizado de [F-10](#f-10) ou do formato de fragmentos, respectivamente.
- A geração DEVE amostrar palavras uniformemente e com reposição sob entradas uniformes, inclusive na modalidade física. É PROIBIDO introduzir viés de módulo, seleção humana de palavras, rearranjo ou filtragem estética. A validade estrutural não comprova origem aleatória nem entropia.

<a id="f-03"></a>
## F-03 · Entropia e força criptográfica

- **Capacidade entrópica** é o logaritmo binário da cardinalidade do espaço. **Entropia real** é a imprevisibilidade sustentada pela fonte e pelo processo, avaliada conservadoramente por min-entropia, inclusive condicionada ao conhecimento do adversário. Uma transformação determinística não cria entropia. **Força criptográfica** depende do custo dos ataques relevantes contra a construção, os parâmetros e o ambiente.
- Para um mnemônico de `p` palavras, com escolhas uniformes, independentes e com reposição, o espaço é `N = 7776^p = 6^(5p)`. A capacidade é `log2(N)` e a busca idealizada de Grover com um único alvo e um oráculo adequado é da ordem de `sqrt(N)` consultas.

| Perfil | Capacidade entrópica | Consultas idealizadas de Grover |
|---|---:|---:|
| 30 palavras | 387,7444 bits | `2^193,8722` |
| 40 palavras | 516,9925 bits | `2^258,4963` |

- A seed de geração qualificada de **40 palavras DEVE ter pelo menos 512 bits reais de min-entropia**, meta conservadora associada à referência de 256 bits na busca quântica idealizada. O perfil de **30 palavras DEVE ter meta própria de min-entropia**, fundamentada, testável e limitada à sua capacidade. É PROIBIDO inferir garantias gerais de força clássica ou quântica do comprimento da representação, da estimativa de consultas ou da meta de geração. Preservar integralmente a reserva entrópica de cada perfil para migrações.

<a id="f-04"></a>
## F-04 · Modelo de ameaça e operação local

- Considerar adversários clássicos e quânticos de longo prazo e avaliar o caminho de ataque mais favorável a eles. Considerar custo de verificação, múltiplos alvos, saídas observáveis, senhas e artefatos expostos, metadados, comprometimento parcial de fragmentos, canais laterais e comprometimento do ambiente ou da cadeia de fornecimento, incluindo navegador, extensões, dispositivo, scripts, desenvolvedor, dependências, atualizações, CI/CD e builds. Entropia adicional não mitiga adulteração do ambiente.
- Processar integralmente os segredos no ambiente local. Todas as operações criptográficas DEVEM funcionar offline após disponibilização íntegra dos artefatos e recursos. Usar recursos locais de versão controlada, sem código executável obtido remotamente ou CDN dinâmica. É PROIBIDO enviar material sensível a backend, telemetria, analytics, armazenamento remoto ou qualquer requisição externa. Tratar conteúdo importado como dados em todas as interfaces.
- Auditar superfícies de entrada, memória, erros e canais laterais relevantes. Usar primitivas e implementações auditáveis, com proteção de operações dependentes de segredos conforme o modelo de ameaça. Documentar pressupostos, limites, riscos residuais e procedimentos de migração e rotação após comprometimento de segredos ou chaves. Distinguir a segurança do segredo-mestre da de cada saída.

<a id="f-05"></a>
## F-05 · Sigilo e ciclo de vida de material sensível

- Minimizar cópias, retenção e exposição de segredos, inclusive em adaptadores, workers, erros e cancelamentos. Aplicar às amostras de geração e ao material intermediário o sigilo da seed. É PROIBIDO incluir segredos em diagnósticos, logs, mensagens de panic, URLs, histórico, caches ou mecanismos de persistência automática. Prevenir captura em dumps quando o ambiente permitir.
- Limpar buffers controlados pelo núcleo quando tecnicamente possível. Explicitar limites de limpeza em JS/WASM, GC, SO, clipboard e ambientes comprometidos. Cópia e exportação exigem ação consciente e aviso proporcional.

<a id="f-06"></a>
## F-06 · Falhas, recursos e resultados parciais

- Cada componente DEVE tratar erros, entradas inválidas e condições excepcionais de modo previsível, seguro e controlado. A falha NÃO DEVE corromper dados, deixar o estado inconsistente, provocar bloqueios ou travamentos ou expor informações indevidamente. Identificar falhas e resultados parciais conforme o contrato de retorno.
- Detectar indisponibilidade de recursos opcionais e oferecer alternativa segura quando viável. Os limites de alocação, processamento, entradas e lotes DEVEM ser explícitos e verificados, inclusive na validação de entradas malformadas, sem redefinir resultados de entradas válidas.

<a id="f-07"></a>
## F-07 · Compartilhamento com limiar

- O núcleo DEVE oferecer Shamir's Secret Sharing (SSS) para backup adicional e recuperação do segredo integral em custódia própria. O mnemônico original permanece utilizável por si só. SSS NÃO DEVE dividir literalmente palavras, truncar o segredo, substituir a KDF ou exigir fragmentos para derivar.
- Em um conjunto de `n` fragmentos, quaisquer `t` fragmentos válidos reconstroem o segredo independentemente da ordem e o compartilhamento tolera até `n−t` perdas. A confidencialidade informacional abaixo do limiar pressupõe coeficientes independentes, genuinamente aleatórios e uniformes, implementação correta e metadados que não vazem o segredo.
- Documentar custódia separada, limiar, perda tolerada, risco de guardar a seed junto aos fragmentos e exposição do segredo já comprometido ou reconstruído.

<a id="f-08"></a>
## F-08 · Derivação determinística indexável

- Derivar de uma seed ou de seu mnemônico convertido por índice individual inteiro positivo ou por quantidade `n` em lote. A indexação pública começa em 1. O lote entrega `1..n` em ordem crescente e cada elemento DEVE ser idêntico à consulta individual correspondente. Acessar qualquer índice diretamente, sem calcular predecessores. Paginação ou fluxo, quando necessários, DEVEM preservar resultados e ordem lógica.
- Para a mesma seed, perfil, índice e parâmetros canônicos, os resultados DEVEM ser idênticos entre execuções, targets e modos de processamento. Relógio, rede, locale, nova aleatoriedade, estado mutável, tamanho de lote e ordem de execução NÃO DEVEM influir. O espaço de índices é extensível e independente do comprimento da senha, da entropia da seed, do contador interno da KDF e de índices externos de contas ou carteiras. A extensibilidade não implica infinitude operacional. Derivação determinística admite colisões em espaços finitos e não estabelece independência informacional entre saídas.

<a id="f-09"></a>
## F-09 · Senhas, capacidade e CROP

- Oferecer senhas indexáveis conforme [F-08](#f-08), com alfabetos personalizados que admitam Unicode e cardinalidade efetiva `A ≥ 2`. É PROIBIDO impor teto arbitrário ao alfabeto além do contrato de comprimento e dos limites de [F-06](#f-06).
- Para `A` símbolos, o espaço nominal de senhas de comprimento `L` tem capacidade `L·log2(A)` bits. Para parâmetros fixos, a entropia real da saída está limitada pela do segredo de origem e pela capacidade do espaço de saída. A força efetiva também depende da KDF, da implementação e do modelo de ataque. Informar grandezas e limites sem somar a entropia de senhas derivadas como a de segredos independentes.
- Retornar por padrão a senha integral de comprimento `Lmax = floor(H/log2(A))`. Nos perfis fundacionais, o orçamento nominal `H = log2(N)` corresponde ao perfil de origem do segredo-mestre conforme [F-03](#f-03), independentemente da modalidade de geração. O mínimo funcional inicial é **8 caracteres**, centralizado e configurável para novas compilações conforme a política do perfil. Rejeitar a configuração com `Lmax` inferior ao mínimo aplicável.
- O comprimento máximo opcional (CROP) DEVE retornar o prefixo exato da senha integral na unidade do alfabeto. Rejeitar representação inválida ou valor fora do intervalo inclusivo entre o mínimo aplicável e `Lmax`. Quantidade de senhas independe desse intervalo. A adequação de uma senha depende da cardinalidade, do comprimento e da viabilidade de verificação offline, entre outros fatores. Mudanças de mínimo ou de política de aceitação DEVEM respeitar [F-11](#f-11).

<a id="f-10"></a>
## F-10 · Artefatos externos

- Gerar seeds e mnemônicos externos da seed-mestre conforme [F-08](#f-08). O escopo obrigatório inclui **Bitcoin, BIP-39, Ethereum e o ecossistema TRON/TRC** e admite novos destinos. BIP-39 identifica o padrão mnemônico. TRC-10, TRC-20 e TRC-721 identificam padrões de tokens. Geração de endereços, transações, consultas remotas e custódia de ativos só integram o escopo mediante requisito expresso.
- Usar domínios separados para artefatos externos e isolar destinos e perfis por padrão. Interoperabilidade intencional DEVE ser expressa no contrato e testada. É PROIBIDO expor a seed-mestre como seed externa, reutilizar material por colisão de identificadores ou atribuir automaticamente à saída a entropia ou resistência pós-quântica da seed-mestre.
- Avaliar a força das saídas pelo espaço, primitivas e parâmetros do destino, entropia de origem e modelo de ataque. Documentar a adequação aos usos declarados, os efeitos do comprometimento da seed-mestre e da exposição de um artefato, e os limites do isolamento. É PROIBIDO declarar compatibilidade sem vetores e testes específicos do alvo.
- Preservar o formato externo estrito, mantendo metadados proprietários fora dele. Um artefato isolado pode não portar dados de reprodução nem permitir recuperar a seed-mestre.

<a id="f-11"></a>
## F-11 · Versionamento e retrocompatibilidade permanente

- **A obrigação de retrocompatibilidade começa no primeiro release oficial.** Antes desse marco, propostas ainda não publicadas como formatos suportados PODEM ser substituídas mediante decisão fundamentada e dispensam coexistência. A partir do primeiro release, nenhuma atualização PODE alterar resultados, interpretação ou recuperabilidade de dados de uma versão publicada. A versão criptográfica é independente das versões do aplicativo, da interface e do build.
- Registrar cada perfil imutavelmente, abrangendo representações, codificação e validação, wordlists e ordem, geração e garantias, KDF/PRF e parâmetros, SSS, domínios, índices, alfabetos, Unicode, comprimento, CROP, perfis externos, metadados e vetores. Fixar dependências ou implementações relevantes ao determinismo. Configuração externa mutável ou opções de build NÃO PODEM redefinir o contrato. Registrar as revisões adotadas das fontes técnicas e verificar erratas. Revisões externas posteriores não alteram automaticamente contratos.
- Identificar inequivocamente tipo, perfil e versão nas representações estruturadas do projeto em toda interface e operação de entrada, incluindo seed, mnemônico e fragmentos. Para entrada bruta, o Núcleo DEVE inferir perfil e versão quando as regras estruturais publicadas e o tipo de entrada admitido pela operação identificarem uma única interpretação. Quando faltar informação para decidir, exigir somente o dado necessário. Rejeitar entradas inválidas, identificadores desconhecidos e conflitos entre dados, metadados ou seleção explícita. É PROIBIDO escolher por preferência, por tentativa de validação ou pelo resultado de uma derivação.
- Preservar metadados e condições de reprodução em todas as interfaces sem depender de serviço, biblioteca externa mutável, conhecimento implícito ou conversão manual.
- Mudança incompatível com versão publicada exige **nova identidade de versão coexistente**. Manter leitura, recuperação e derivação de dados legados conforme suas regras históricas, distinguindo recuperação legada de geração nova. É PROIBIDO migrar automaticamente, reinterpretar dados, fazer downgrade implícito, falsificar resultados históricos ou apresentar como seguro um perfil comprometido. Vulnerabilidades em perfis antigos exigem alertas e correção ou migração explícita.
