# RCF — Núcleo criptográfico mnemônico e geração determinística de senhas

**Estado:** baseline normativo de pré-implementação; contratos pendentes identificados na §11.  
**Escopo:** núcleo Rust, interfaces WASM/nativas, aplicação web estática, documentação, validação, distribuição e evolução compatível.

## 1. Autoridade normativa e invariantes

`DEVE` / `NÃO DEVE` / `É PROIBIDO` estabelecem obrigações; `PODE`, permissões; `PREFERIR`, orientação substituível por alternativa superior fundamentada. Pendências não são decisões aprovadas.

- O projeto DEVE fornecer geração e conversão reversível de segredo-mestre mnemônico de alta entropia, custódia/recuperação por Shamir's Secret Sharing (SSS) e geração determinística de senhas, visando segurança de longo prazo, inclusive perante ameaças quânticas.
- O baseline imutável é **Diceware com a wordlist longa EFF (7.776 palavras), 40 palavras, mínimo de 512 bits reais de entropia na geração qualificada, SSS como mecanismo adicional de recuperação e preservação integral do segredo original**. SSS NÃO DEVE aumentar o número de palavras do mnemônico principal a memorizar.
- São imutáveis também os contratos criptográficos, representações, parâmetros e resultados de cada versão publicada. A evolução incompatível DEVE constituir nova versão coexistente (§7), nunca substituição ou reinterpretação silenciosa. O baseline não exige BIP-39, SLIP-39 nem compatibilidade com carteiras de criptomoedas.
- Antes de implementar ou modificar, inspecionar o estado real do repositório, contratos, versões, testes, dependências e artefatos. NÃO presumir arquitetura existente, interfaces, decisões ou fatos ausentes. Resolver divergências documentadamente, sem regressão; não contornar pendências materiais por defaults arbitrários.
- Liberdade de implementação NÃO autoriza alterar invariantes, enfraquecer segurança, invalidar dados ou quebrar compatibilidade. Preferências técnicas NÃO constituem restrições absolutas. Centralizar regras, configurações e contratos comuns; modularizar especializações; evitar duplicação normativa e de implementação.

## 2. Modelo de segurança e vocabulário

- **Mnemônico:** sequência ordenada de 40 palavras do vocabulário fundacional; constitui representação integral do segredo, não uma senha escolhida pelo usuário.
- **Seed / segredo-mestre:** representação binária ou numérica canônica, reversível e sem perda do mnemônico; distinta de chaves, hashes e senhas derivados. NÃO confundir comprimento da representação com entropia efetiva.
- **Entropia real:** imprevisibilidade fundamentada na fonte e no processo de geração; **capacidade entrópica** é o limite matemático do espaço de resultados. Nenhuma transformação determinística cria entropia nova.
- **SSS:** compartilhamento criptográfico com limiar de recuperação, não divisão literal de palavras nem, isoladamente, cifragem ou autenticação dos fragmentos.
- **KDF:** derivação criptográfica determinística, com domínios distintos por finalidade e contexto; a força de segurança depende das primitivas e parâmetros, não apenas da seed.

### 2.1. Margem pós-quântica

Para 40 escolhas uniformes, independentes, com reposição, dentre 7.776 palavras, o espaço é `N = 7776^40 = 6^200` e `log2(N) ≈ 516,9925 bits`. A busca exaustiva idealizada de Grover teria ordem `sqrt(N) ≈ 2^258,4963` consultas, sob hipóteses ideais. A referência de 256 bits e a meta de pelo menos 512 bits de entropia do segredo são decisões conservadoras de projeto, não exigências universais do NIST.

O projeto DEVE preservar a reserva entrópica para futuras migrações sem truncamento irreversível. É PROIBIDO atribuir automaticamente 512 bits de força clássica ou 256 bits de força quântica a toda senha, KDF, algoritmo ou implementação. A segurança efetiva depende do caminho de ataque mais favorável, das saídas observáveis, do adversário, da força da primitiva, da entropia condicional e do ambiente. Avaliar ataques clássicos, quânticos, multi-alvo, comprometimento parcial de fragmentos, exposição de senhas derivadas e comprometimento intencional da cadeia de fornecimento.

## 3. Núcleo criptográfico — geração, conversão e custódia

### 3.1. Mnemônico e seed

O Rust DEVE gerar novos pares mnemônico/seed e converter ambos os sentidos, com igualdade canônica em round-trip, preservando ordem, repetições, zeros iniciais e todas as combinações válidas. A wordlist oficial longa EFF DEVE ser incorporada, ordenada segundo um contrato congelado, identificada por versão e digest de integridade; validar procedência, unicidade, cardinalidade e licença. Não traduzir, substituir, reordenar ou atualizar a lista de uma versão publicada.

- Gerar 40 palavras por sorteios independentes, uniformes e com reposição, sem viés de módulo, seleção humana, rearranjo ou rejeição estética de palavras. Uma sequência importada válida pode ter baixa entropia: não certificá-la como aleatória pela aparência ou tamanho.
- Fixar antes da publicação a bijeção entre as sequências e o intervalo `[0, N−1]`, a ordem dos dígitos, base, endianness, largura, formato e validação de seed. Uma representação binária integral desse espaço requer **517 bits de capacidade** (65 bytes se largura fixa em bytes, com bits excedentes e valores fora do intervalo rejeitados). Uma seed limitada a 512 bits não representa todas as sequências de 40 palavras; hash, redução modular e truncamento NÃO são conversões reversíveis.
- Validar comprimento, vocabulário, codificação, limites, separadores e normalização conforme a versão. Rejeitar ambiguidades e dados inválidos; não corrigir silenciosamente, reordenar, completar ou adivinhar palavras. A normalização admissível não pode fundir segredos distintos.
- O formato textual puro não inclui checksum nem metadados por definição; nem toda troca por outra palavra válida é detectável. Prever verificação de integridade externa/versionada onde aplicável, sem confundir checksum com autenticação, sem substituir palavras aleatórias por checksum e sem exigir palavras adicionais para memorizar. Documentar limites de detecção.

### 3.2. Aleatoriedade e garantia de entropia

A geração DEVE utilizar as fontes criptograficamente mais seguras e confiáveis disponíveis por target, priorizando CSPRNG nativo adequado, com falha fechada se indisponível. É PROIBIDO usar PRNG comum, relógio, identificadores, contadores ou fallback inseguro como fonte suficiente de segredo.

- Avaliar procedência, independência, min-entropia, condicionamento, estado interno, reseeding, força e limites das fontes. Não confundir a saída de 517 bits de um DRBG com 517 bits reais de entropia: um estado inicial de 256 bits, sem contribuição adicional independente, não satisfaz a meta de 512 bits reais. Chamadas repetidas não comprovam entropia adicional.
- DEVE existir modalidade qualificada de geração que fundamente pelo menos 512 bits reais de entropia, sem promessa superior à evidência. PREFERIR contribuição física verificável e independente do software quando as garantias do target forem insuficientes; 200 lançamentos independentes de dados honestos de seis faces constituem referência matemática para 40 palavras Diceware. A contribuição do usuário PODE ser exigida quando necessária. O software NÃO DEVE alegar que verificou a honestidade física dos lançamentos ou de uma fonte não observável.
- Avaliar eventos de mouse em área dedicada ou técnica superior como contribuição complementar; NÃO contabilizar sua entropia sem modelo e evidência. Combinar fontes por método analisado, preservando a segurança frente a fontes previsíveis ou comprometidas conforme o modelo de ameaça; não somar estimativas de fontes correlacionadas. Evitar condicionamento que reduza a capacidade abaixo do requisito.
- Se não for possível fundamentar a meta, bloquear a classificação/geração como perfil fundacional qualificado; eventual modalidade de menor garantia dependerá de aprovação expressa, identificação e documentação, sem downgrade automático. Importação, conversão e recuperação permanecem possíveis, sujeitas à validação; nenhuma delas depende de nova aleatoriedade.
- Documentar por target fontes, garantias, limitações, falhas e metodologia de avaliação, considerando NIST SP 800-90 A/B/C. Testes estatísticos isolados não demonstram min-entropia nem segurança de um gerador.

### 3.3. Shamir's Secret Sharing

O Rust DEVE gerar fragmentos e reconstruir exatamente a seed/mnemônico a partir de um conjunto autorizado, utilizando implementação SSS madura, auditável e compatível com a representação integral. O mnemônico original permanece utilizável independentemente dos fragmentos; SSS é backup adicional, não KDF nem requisito de cada derivação.

- Parametrizar número de fragmentos `n` e limiar `t`; validar limites matemáticos e operacionais, coordenadas não nulas e únicas, conjunto, versão, formato, duplicações e consistência. Para modalidade efetivamente distribuída, `2 ≤ t ≤ n`. Não assumir `3 de 5` ou qualquer outro default: foi apenas exemplo explicativo no histórico.
- Em um SSS ideal, quaisquer `t` fragmentos válidos do mesmo conjunto reconstroem o segredo; menos de `t` não o revelam. Até `n−t` perdas são toleráveis. A garantia informacional depende de coeficientes aleatórios independentes e uniformes, implementação e metadados; avaliar vazamentos de checksums/digests, passphrases ou outros componentes e não declarar sigilo perfeito se não se aplicar.
- Cada compartilhamento DEVE usar aleatoriedade nova adequada à força exigida. Os fragmentos podem variar entre execuções sobre a mesma seed; a reconstrução e a derivação de senhas permanecem determinísticas. Não reutilizar aleatoriedade de compartilhamento.
- Preservar identificação inequívoca do conjunto e seus parâmetros, versão e mecanismo de integridade. Rejeitar mistura de conjuntos, fragmentos duplicados/insuficientes ou inconsistentes detectáveis; documentar os limites de detecção e o tratamento de fragmentos adulterados. Checksum não autentica adversário ativo. Não prometer correção de erros ou verificação de autenticidade sem mecanismo correspondente.
- SSS NÃO DEVE reduzir silenciosamente o segredo, exigir memorização de palavras adicionais ou impor formato SLIP-39. SLIP-39 PODE ser avaliado somente se suportar toda a representação e o modelo de segurança; sua extensão para comprimentos superiores não garante interoperabilidade com implementações existentes. Formato, codificação e parâmetros são pendências da §11.
- Documentar custódia separada, risco de manter a seed completa junto aos fragmentos, quantidade necessária para reconstrução, perda tolerada e exposição do segredo após recuperação. Não declarar que SSS protege uma seed já comprometida.

## 4. Geração determinística de senhas

### 4.1. Contrato funcional

O núcleo Rust DEVE produzir senhas determinísticas a partir da seed ou do mnemônico convertido, aceitando alfabeto como string ou array de caracteres, índice individual positivo ou quantidade `n` (sequência `1..n`), e comprimento máximo opcional (CROP). A indexação pública começa em 1; definir representação, limites, erros e compatibilidade antes de publicar a interface.

- Obter a senha de qualquer índice diretamente, sem gerar predecessoras. Gerar lote em ordem crescente, com equivalência exata entre o elemento `i` do lote e a consulta individual de `i`. Usar paginação, processamento em fluxo ou limites explícitos quando necessário, sem alterar o resultado.
- O espaço de índices NÃO DEVE estar artificialmente ligado ao comprimento da senha ou à entropia da seed. A sequência é extensível em princípio, sujeita a limites explícitos da representação, KDF, recursos e interface; NÃO prometer infinitude literal ou unicidade global em um espaço finito de senhas.
- Mesma seed, versão, índice, alfabeto e demais parâmetros determinísticos normalizados DEVEM produzir resultado idêntico entre execuções, plataformas e modos de processamento. Não depender de relógio, rede, locale, randomização nova ou estado mutável.
- Permitir alfabetos personalizados; validar cardinalidade, duplicatas, unidades de caractere, ordem, Unicode e normalização. É PROIBIDO alterar silenciosamente ordem/conteúdo, aceitar alfabetos degenerados (`A < 2`) ou causar viés por duplicação ou redução modular inadequada. String e array semanticamente equivalentes DEVEM produzir a mesma representação canônica.
- Alfabeto padrão preferencial: `a-zA-Z0-1` mais símbolos imprimíveis comuns apropriados a senhas, conforme texto original. A abrangência dos dígitos (`0-1` literal versus `0-9`) e símbolos exatos ainda requer confirmação (§11). Centralizar e versionar a lista e a ordem definitivas.

### 4.2. Derivação e separação de domínios

Utilizar KDF/PRF consolidada, normatizada e auditável, com parâmetros e limites fundamentados para a orientação pós-quântica. KMAC256 conforme NIST SP 800-185 e SP 800-108 Rev. 1 é **preferência técnica já discutida**, não contrato algorítmico publicado; HKDF-SHA512 é alternativa a avaliar. Argon2id (RFC 9106) PODE ser avaliado caso um futuro perfil inclua passphrase de baixa entropia; não é necessário por princípio para um segredo genuinamente aleatório, nem funcionalidade adicional já aprovada.

- Consumir toda a seed canônica conforme o contrato; preservar o original mesmo se uma primitiva derivar material de tamanho inferior. Não armazenar somente um hash, digest ou chave derivada em substituição à seed.
- Fixar PRF/KDF, enquadramento de entradas, codificação, separação de domínios, versão, contexto, índice, alfabeto e método de expansão/amostragem. Usar codificação inequívoca, com comprimentos ou delimitação injetiva, evitando colisões de concatenação. Não reutilizar material de domínios incompatíveis.
- Individualizar criptograficamente cada índice. Conhecer uma ou diversas senhas não DEVE fornecer método prático de recuperar a seed ou prever outras senhas além dos limites das primitivas e do modelo de ameaça. Não prometer independência informacional de saídas deterministicamente relacionadas.
- Converter material pseudoaleatório em caracteres sem viés evitável, respeitando limites da KDF, contadores e rejeições; não adotar construção criptográfica própria sem justificativa, revisão e vetores independentes. CROP e tamanho de lote não podem alterar o domínio ou material da senha integral.

### 4.3. Comprimento, capacidade entrópica e CROP

Se `A` é a cardinalidade efetiva do alfabeto, uma senha uniforme de `L` caracteres tem capacidade `L·log2(A)` bits. Sua entropia real não excede a do segredo de origem e a segurança computacional também é limitada pela KDF, pela implementação e pelo modelo de ataque. Uma saída mais longa não cria entropia.

- Retornar por padrão a senha integral, de maior comprimento permitido pelo orçamento entrópico `H` definido para a versão: `Lmax = floor(H/log2(A))`. A versão DEVE explicitar `H`, sua relação com a seed e a distinção entre capacidade nominal da saída e força de segurança efetiva; não vender comprimento como garantia de entropia. Fixar se o orçamento é 512 bits conservadores ou a capacidade integral da seed e como tratar limites da primitiva (§11).
- Implementar a regra de limite por comparação exata de inteiros quando `H` for definido como cardinalidade do espaço (`A^L ≤ N`); para orçamento inteiro em bits, comparar `A^L ≤ 2^H`. Não deixar arredondamentos de ponto flutuante decidirem fronteiras entre targets.
- CROP DEVE retornar o prefixo da senha integral no comprimento solicitado, sem rederivar a senha em função do corte. Aceitar comprimento positivo até `Lmax`; rejeitar pedidos superiores ou inválidos com erro explícito. A ausência de CROP retorna a senha integral. A unidade de corte deve coincidir com a unidade de caractere do alfabeto.
- Se `Lmax < 1`, rejeitar configuração. A quantidade de senhas solicitadas é independente do limite individual. Informar capacidade e limites sem somar entropia de senhas derivadas como se fossem segredos independentes.

## 5. Arquitetura Rust e multitarget

- Linguagem principal e autoridade funcional: **Rust**. Target primário: WASM para navegadores; secundários: bibliotecas nativas Windows, Linux e macOS (DLL, `.so`, `.dylib` ou equivalente adequado), expondo exclusivamente interfaces necessárias aos consumidores. HTML, TypeScript e SCSS compõem a UI, sem duplicar a lógica criptográfica em JS.
- Organizar módulos coesos, aninhamento estrutural e separação de responsabilidades; PREFERIR `./src/` para núcleo principal quando adequado. Segregar fontes, interfaces/adaptadores, configurações, recursos/wordlists, ferramentas, testes, documentação e artefatos por target. Centralizar constantes e configurações relevantes, distinguindo defaults mutáveis de contratos congelados.
- Maximizar compartilhamento do núcleo Rust. Adotar microfunções, micrométodos e tipos coesos (structs/enums/traits, equivalentes às microclasses solicitadas) reutilizáveis, inclusive pequenas operações; evitar fragmentação artificial, abstração sem benefício e reimplementação. Priorizar desempenho, segurança, baixo acoplamento e manutenção.
- Aplicar `cfg`/`cfg_attr` na menor unidade apropriada onde diferenças de target exigirem. Isolar diferenças inevitáveis nos adaptadores; não bifurcar algoritmos ou contratos. Preservar nomes, parâmetros, interfaces, erros, ordem de chamadas e semântica entre targets tanto quanto possível; documentar diferenças justificadas.
- Escolher execução mono/multithread conforme workload, desempenho e limitações do target; nenhuma estratégia PODE alterar resultados. Limitar alocações e processamento conforme recursos e entradas. Operações WASM demoradas NÃO DEVEM bloquear a UI (§8).
- Documentar com rustdoc todas as funções, métodos, estruturas, tipos, traits e interfaces públicas. Cada arquivo DEVE conter cabeçalho funcional adequado ao formato; comentar sucintamente pontos críticos e sequências não evidentes, sem redundância, obviedades ou exposição de segredos.
- Interfaces nativas DEVEM estabelecer ABI, convenções de chamada, ownership, duração e liberação de buffers, tamanhos, codificação, erros e limites; impedir unwind Rust através de fronteira FFI e validar entradas externas. Interfaces WASM DEVEM definir conversão de tipos e tratamento de falhas sem perda de precisão dos índices. Não expor APIs internas desnecessárias.

## 6. Segurança operacional e cadeia de fornecimento

- Processar segredos integralmente no ambiente local, sem backend, telemetria, analytics, requisições remotas, armazenamento remoto ou envio de dados sensíveis. A publicação estática não é autorização para transmitir seed, palavras, fragmentos ou senhas. Operações criptográficas DEVEM ser utilizáveis offline após disponibilização íntegra dos artefatos e recursos requeridos.
- Minimizar cópias, tempo de retenção e exposição de segredos em memória; limpar buffers sob controle do núcleo quando possível, evitar logs, panic messages, dumps, histórico, URL, armazenamento persistente e cache contendo segredos. Não prometer zeroização completa em JS/WASM, GC, SO, clipboard ou ambiente comprometido. Copiar/exportar segredos apenas mediante ação consciente, com advertências proporcionais. Não persistir segredo por padrão.
- Considerar execução em navegador potencialmente comprometido, extensões, scripts, updates, dependências, CI/CD, dispositivos e builds adulterados. Ameaça de desenvolvedor malicioso não é mitigada por aumento de entropia. Oferecer meios verificáveis de distribuição local/offline, privilegiar código aberto auditável, revisão independente, dependências mínimas e pinadas, procedência, integridade dos artefatos e builds reproduzíveis quando tecnicamente viáveis; explicitar limitações.
- Evitar código remoto executável, CDN dinâmico e dependências de rede em operações sensíveis; aplicar políticas de conteúdo e isolamento compatíveis com a aplicação. Auditar superfícies de entrada, memória, side channels relevantes e erros; impor limites de recursos contra entradas malformadas sem quebrar contratos válidos.
- Revisar dependências e vulnerabilidades, licenças e cadeia de build; atualizar de forma controlada, executar testes de regressão e vetores de todas as versões. Não introduzir algoritmos próprios, downgrade ou alterações de segurança silenciosas. Documentar modelo de ameaça, pressupostos, limites e procedimento de migração de segredos/chaves comprometidos.

## 7. Versionamento e retrocompatibilidade permanente

**Nenhuma atualização PODE alterar resultados, interpretação ou recuperabilidade de dados publicados sob uma versão anterior.** A versão criptográfica é independente da versão do aplicativo e do build.

- Registrar imutavelmente cada perfil criptográfico: wordlist e ordem, normalização, formatos, codificação, endianness, serialização, KDF/PRF, parâmetros, separação de domínios, indexação, alfabetos, cálculo de comprimento, CROP, SSS, metadados, regras de geração/validação e vetores. Fixar também dependências ou implementações relevantes ao determinismo; versões publicadas nunca usam configuração externa mutável como autoridade.
- Identificar formatos e versões por metadados inequívocos nas representações estruturadas de seed, mnemônico e fragmentos, independentemente da interface de entrada. O mnemônico puro de 40 palavras e a seed binária bruta podem não carregar versão: inferir apenas quando o formato identificar um único perfil possível. Caso haja múltiplas interpretações, exigir seleção explícita/informação de versão e rejeitar resolução arbitrária, heurísticas ou tentativa de adivinhar pelo sucesso da derivação. Não acrescentar palavras obrigatórias à memória para resolver versionamento.
- Preservar metadados necessários à recuperação sem depender de serviços, bibliotecas externas mutáveis, conhecimento implícito ou conversão manual. A UI DEVE orientar a seleção quando inevitável. Não converter automaticamente entradas legadas em perfil novo.
- Evolução incompatível DEVE receber nova identidade de versão e coexistir com as anteriores. Manter leitura, recuperação e derivação de dados legados, com alertas de segurança quando necessário. Proibir downgrade automático; vulnerabilidade em versão antiga requer correção/migração explícita sem falsificar resultados antigos nem apresentar perfil comprometido como seguro. Suporte legado não implica recomendação de nova geração insegura.
- PREFERIR internalizar componentes determinísticos versionados no núcleo Rust; dependências incorporadas, compiladas ou pinadas são admissíveis se preservarem os contratos, auditabilidade e vetores. Avaliar tamanho, compatibilidade e desempenho por target; não aumentar bundle sem necessidade. Fontes externas de entropia são exceção apenas para operações que requerem aleatoriedade nova.

## 8. Aplicação web e experiência do usuário

- Aplicação estática client-side, com interface elegante, profissional, delicada, organizada, segmentada e sem poluição. Disponibilizar formulários e controles intuitivos para todas as funcionalidades de usuário expostas pelo Rust: geração, conversão, validação, compartilhamento, recuperação e senhas individuais/em lote, parâmetros, alfabeto e CROP. Interfaces técnicas de gestão de memória não exigem controles de usuário.
- Priorizar iconização, textos breves e hierarquia visual clara, sem sacrificar acessibilidade ou compreensão por leigos; mensagens, validações, estados e erros claros. Operações demoradas DEVEM preservar responsividade, com worker, divisão de workload ou solução superior, progresso/estado e cancelamento quando aplicável; evitar congelamento, resultados parciais confundidos com sucesso e retenção indevida de segredos.
- Utilizar HTML, TypeScript e SCSS, estilos e componentes reutilizáveis. PREFERIR `.tsx` e Preact quando complexidade e reutilização justificarem; Vite + Preact PODE ser adotado. Preferir bibliotecas open source confiáveis, mantidas, consolidadas e leves; Font Awesome ou equivalentes e bibliotecas de componentes são opcionais por benefício demonstrável. Incluir nos artefatos exclusivamente recursos utilizados e dependências necessárias; eliminar ícones, estilos, componentes e código não utilizados sem retirar suporte criptográfico legado.
- Integrar documentação acessível e contextual à UI, sem transformar a tela principal em manual. Explicar finalidade, quando usar, conceitos (seed, mnemônico, SSS, entropia, geração determinística), parâmetros, opções, resultados, fluxos, limitações, validações, segurança e erros; diferenciar capacidade nominal, garantia real e força criptográfica em linguagem clara. Advertir sobre memorização de 40 palavras e necessidade de recuperação confiável, sem enviar segredos a terceiros.
- Disponibilizar links acessíveis à página oficial do repositório GitHub e às respectivas Releases, centralizados e obtidos do repositório real, nunca inventados. Links não podem transportar dados sensíveis.

## 9. Build, publicação e documentação de integração

- Node.js **24 ou superior**; JavaScript/TypeScript com política **ESNext − 2 anos**, formalizada em alvo de compilação e matriz de navegadores verificável (§11). Fixar ferramentas por build e preservar reprodutibilidade histórica; não presumir que o ambiente de execução acompanha versões futuras. Rust permanece núcleo funcional.
- Outras linguagens PODEM apoiar build quando houver vantagem demonstrável; Assembly junto ao Rust somente mediante justificativa, ganho de eficiência comprovado, portabilidade e segurança preservadas. Jekyll PODE ser utilizado, sem obrigatoriedade.
- Publicar a página estática no GitHub Pages exclusivamente via GitHub Actions, com build explícito e deploy de artefato estático; É PROIBIDO depender do build/publicação nativos por branch do Pages. Automatizar compilação, testes e separação/distribuição de WASM, página e bibliotecas nativas por plataforma/arquitetura suportada; disponibilizar artefatos nativos nas Releases com identificação de target, versão e integridade. Não publicar segredos de teste reais nem credenciais.
- Documentar todas as interfaces efetivamente expostas a navegador e consumidores nativos: nome exato, target, função, funcionamento, finalidade, quando usar, parâmetros, retornos, erros, pré-condições, dependências, restrições, ownership/ABI quando aplicável e ordem de invocação. Fornecer fluxos completos e ordenados de geração, conversão nos dois sentidos, SSS, recuperação e senhas individuais/em lote/CROP, com exemplos exclusivamente sintéticos e reproduzíveis. Preservar contratos entre targets e justificar diferenças.

## 10. Verificação, qualidade e bloqueios de entrega

Antes de declarar implementação concluída ou publicar qualquer perfil, DEVE haver evidência reproduzível dos seguintes critérios:

| Área | Critérios mínimos de aceitação |
|---|---|
| Mnemônico/seed | Wordlist íntegra com 7.776 entradas únicas; round-trip e vetores para mínimo, máximo, zeros iniciais, repetições, ordem e fronteiras; rejeição de valores fora do espaço e entradas inválidas; nenhuma redução a 512 bits de capacidade. |
| Entropia | Evidência de fontes e modelo de min-entropia por target; amostragem sem viés; falhas de RNG bloqueiam geração; teste de ausência de fallback inseguro; distinção de modalidades/garantias; estatística não substitui avaliação de fonte. |
| SSS | Vetores e testes de todos os quóruns em casos pequenos e amostragens fundamentadas nos demais; reconstrução exata, insuficiência, duplicatas, conjuntos incompatíveis, adulteração detectável, limites, aleatoriedade nova e análise de vazamento. |
| KDF/senhas | Vetores da primitiva e do contrato completo, comparação independente; individual/lote equivalentes, acesso direto a índice elevado, repetibilidade, alfabeto/Unicode, fronteiras de comprimento, viés, CROP como prefixo, erros e separação de domínios; não confundir colisão possível com falha do determinismo. |
| Multitarget | Mesmos vetores byte a byte em WASM e bibliotecas nativas suportadas; testes de ABI/ownership, falhas, recursos, precisão e execução mono/multithread. |
| Compatibilidade | Todos os vetores históricos preservados; formatos antigos recuperáveis; versões ambíguas rejeitadas/selecionadas explicitamente; nenhuma alteração retroativa de resultados. |
| Segurança e UI | Revisão criptográfica independente antes de recomendar produção; testes de entradas malformadas/fuzzing quando aplicável; ausência de exfiltração ou persistência não autorizada; offline, responsividade, mensagens, documentação contextual, links reais e limites de exposição. |
| Distribuição | CI aprovado por target, build limpo, dependências e recursos necessários, artefatos identificáveis, integridade, documentação de integração, publicação Pages via Actions e Releases correspondentes. |

A validação DEVE incluir testes unitários, integração, propriedades, regressão, casos negativos e fronteiras; detectar falsos positivos/negativos na validação e nas declarações de sucesso. Não declarar auditoria, segurança formal, compatibilidade ou entropia comprovada apenas porque o código compila ou os testes passam. Registrar decisões, fontes, vetores, riscos residuais, evidências e pendências com rastreabilidade. Nenhum contrato material pendente PODE ser publicado como definitivo.

## 11. Registro de decisões e pendências bloqueantes

O baseline das §§1–4 é aprovado como direção fundacional; não confundir com perfil binário/algorítmico já publicado. As seguintes decisões exigem especificação técnica, justificativa e aprovação quando houver alternativa material. Desenvolvimento preparatório PODE prosseguir sem congelar contratos; NÃO publicar dados interoperáveis definitivos ou alegar conformidade integral enquanto pendentes.

| ID | Decisão em aberto / alternativas e efeitos |
|---|---|
| P01 | **Codificação da seed e versões:** bijeção posicional base 7776 é candidata natural, mas ordem, representação/serialização, endianness, envelope, normalização e checksums exatos precisam ser fixados. Representação de 65 bytes é opção, não formato publicado; mnemônico puro precisa de versão inequívoca ou seleção. |
| P02 | **Geração qualificada por target:** definir evidência aceitável de ≥512 bits de min-entropia, fontes independentes e combinação/condicionamento; fonte física verificável é preferencial quando CSPRNG não permite demonstrar essa meta. Definir experiência de contribuição adicional e se haverá modalidade explicitamente inferior, sem comprometer baseline. |
| P03 | **SSS:** confirmar se `t` e `n` serão sempre escolhidos pelo usuário, perfis predefinidos ou ambos; limites, campo finito, biblioteca, formato/metadata, checksums, eventual autenticação e codificação de fragmentos. `3 de 5` não foi aprovado como default; maior limiar aumenta resistência à exposição, menor limiar facilita recuperação. Não presumir SLIP-39. |
| P04 | **KDF:** aprovar algoritmo e perfil exatos após análise (KMAC256 preferencial, HKDF-SHA512 alternativa), parâmetros, enquadramento, domínios, expansão e mapeamento uniforme. Saída longa não excede automaticamente força da primitiva. Não fixar passphrase adicional/Argon2id como obrigação não solicitada. |
| P05 | **Alfabeto:** confirmar se `0-1` é literal ou pretendia `0-9`; definir símbolos, ordenação, unidade Unicode, tratamento de duplicatas e normalização. Essas escolhas alteram resultados e DEVEM ser versionadas. |
| P06 | **Comprimento de senha:** aprovar orçamento `H` (512 bits conservadores ou espaço nominal integral `log2(N)`), distinguir força da KDF e garantir cálculo exato; definir limites de índices/lotes, tipos de retorno, erro e semântica operacional de CROP conforme §4. |
| P07 | **Interfaces e build:** definir nomes/ABI/API e envelopes concretos após inspeção do repositório, arquiteturas suportadas em cada SO, política verificável de ESNext − 2 anos, matriz de browsers, limites operacionais e URLs GitHub reais. |

Não reabrir decisões consolidadas por mera preferência de implementação. Questões materiais DEVEM ser apresentadas ao responsável com alternativas, consequências e recomendação fundamentada; não repetir perguntas já respondidas. Toda decisão aprovada que altere derivação ou interpretação DEVE integrar a especificação versionada e respectivos vetores antes da publicação.

## 12. Referências técnicas de fundamentação

Referências não substituem os contratos do projeto; preservar revisões exatas adotadas em cada perfil, verificar erratas e mudanças sem incorporação automática de comportamento novo.

- EFF — [Dice-Generated Passphrases](https://www.eff.org/dice), wordlist longa e seleção por dados.
- NIST — [PQC FAQs](https://csrc.nist.gov/projects/post-quantum-cryptography/faqs), contexto e limites das comparações pós-quânticas.
- NIST — [SP 800-90A](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final), [SP 800-90B](https://csrc.nist.gov/pubs/sp/800/90/b/final), [SP 800-90C](https://csrc.nist.gov/pubs/sp/800/90/c/final), [IR 8427](https://csrc.nist.gov/pubs/ir/8427/final), aleatoriedade, entropia e condicionamento.
- NIST — [SP 800-185](https://csrc.nist.gov/pubs/sp/800/185/final), [SP 800-108 Rev. 1 upd. 1](https://csrc.nist.gov/pubs/sp/800/108/r1/upd1/final), KMAC e KDF.
- Shamir — [How to Share a Secret (1979)](https://doi.org/10.1145/359168.359176); [SLIP-0039](https://github.com/satoshilabs/slips/blob/master/slip-0039.md), referência comparativa de SSS mnemônico, não adoção obrigatória.
- IETF — [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869) (HKDF), [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106) (Argon2).

**Critério absoluto:** nenhuma otimização, refatoração, evolução ou atualização de dependências pode alterar silenciosamente o núcleo criptográfico, quebrar retrocompatibilidade, reduzir garantias de segurança ou invalidar resultados estabelecidos.
