# Estrutura do repositório, dependências e distribuição

<a id="r-01"></a>
## R-01 · Fronteira entre Núcleo e UI

- Estruturar desde o início o repositório único para futura divisão em dois repositórios independentes, Núcleo e UI. É PROIBIDO exigir repositórios separados ou introduzir complexidade sem benefício para antecipar essa divisão. A UI DEVE consumir exclusivamente as interfaces públicas e os contratos do Núcleo. O Núcleo NÃO DEVE depender da UI, exigir sua presença ou incorporar apresentação ou interação. A autoridade funcional é a de [N-09](nucleo.md#n-09). É PROIBIDO manter implementação paralela da lógica criptográfica no frontend.
- Explicitar a dependência direcional da UI sobre os artefatos públicos versionados do Núcleo, com origem, versão, compatibilidade e procedimento de obtenção documentados. Cada domínio DEVE declarar suas entradas de build, dependências, comandos e saídas. Compilar e testar o Núcleo sem a árvore da UI. Compilar e testar a UI com o artefato público do Núcleo e sem sua árvore privada.
- É PROIBIDO depender de caminhos relativos entre árvores privadas, configuração implícita de raiz, importação de fontes internas ou dependências transitivas não declaradas que impeçam a extração. Integração local PODE facilitar o desenvolvimento se consumir a mesma fronteira pública usada pela UI isolada. Recursos compartilháveis DEVEM ter um proprietário e uma forma de consumo explícita, sem replicação de autoridade ou acoplamento artificial.

<a id="r-02"></a>
## R-02 · Organização, nomes e responsabilidades

- Separar as árvores `nucleo/` e `ui/`. Dentro de cada domínio, segregar fontes, adaptadores, recursos, configurações, ferramentas, dependências, testes, documentação e saídas de build, distinguindo artefatos por target. PREFERIR `src/` na raiz do Núcleo. As wordlists e demais recursos normativos usados pelo Núcleo pertencem a esse domínio.
- Manter na raiz apenas coordenação transversal, como documentação normativa, licenciamento e orquestração que não seja dependência privada de build. Centralizar contratos, constantes e configurações com seu proprietário e distinguir defaults mutáveis dos valores congelados por [F-11](fundamentos.md#f-11).
- A coordenação do projeto mantém os arquivos oficiais da marca em [`recursos/identidade-visual/`](../recursos/identidade-visual/). Os targets que distribuem a marca DEVEM declarar os arquivos utilizados como entradas de empacotamento.
- Organizar módulos coesos e aninhados quando adequado. Reutilizar funções e métodos pequenos e tipos coesos, inclusive em operações simples, quando reduzirem duplicação e acoplamento. Evitar fragmentação e abstrações sem benefício. Priorizar segurança, desempenho e manutenção.
- Usar nomes que identifiquem responsabilidade e domínio e observar convenções da linguagem. Nomes concretos, organização física de crates e arquivos, bibliotecas auxiliares/bindings e limites operacionais são decisões justificadas pelos targets, necessidades e testes. Interfaces públicas obedecem a [N-09](nucleo.md#n-09). Cada arquivo DEVE ter cabeçalho funcional adequado ao formato. Comentar pontos críticos e sequências não evidentes com concisão e conforme [F-05](fundamentos.md#f-05).

<a id="r-03"></a>
## R-03 · Dependências e cadeia de fornecimento

- PREFERIR código aberto auditável e dependências mínimas, confiáveis, consolidadas, leves, mantidas e fixadas. Usar somente código, estilos, ícones, recursos e dependências necessários nos artefatos, preservando suporte criptográfico legado. Auditar vulnerabilidades, licenças, origem e cadeia de build. Avaliar alternativas por evidência, maturidade, manutenção, compatibilidade, viabilidade e benefício mensurável de segurança, desempenho ou confiabilidade, considerando tamanho e custo por target.
- Atualizar dependências sob controle, executando regressões e vetores de todas as versões e respeitando as restrições de downgrade e migração de [F-11](fundamentos.md#f-11). É PROIBIDO introduzir algoritmos criptográficos próprios ou alterações silenciosas de segurança.
- Oferecer distribuição local/offline com integridade e procedência verificáveis. Especificar fonte de confiança para verificar manifesto, digest ou assinatura. Um digest obtido pelo mesmo canal comprometido não autentica o artefato.

<a id="r-04"></a>
## R-04 · Build, publicação e artefatos

- Usar **Node.js 24 ou superior** na cadeia de build que o utiliza. Definir versões mínimas de SO com evidência de suporte. Automatizar compilação, testes, empacotamento e distribuição por target e arquitetura. Fixar ferramentas, dependências e demais entradas por build. Os builds DEVEM ser verificáveis e historicamente reproduzíveis. Demonstrar reprodução byte a byte quando tecnicamente viável. Justificar limites, registrar fontes de variação e verificar separadamente os componentes que não puderem ser reproduzidos byte a byte. Outras linguagens PODEM apoiar o build mediante vantagem demonstrável. Jekyll é opcional.
- Publicar a página estática no **GitHub Pages exclusivamente via GitHub Actions**, com build explícito e deploy de artefato estático. É PROIBIDO depender do build ou deploy nativo por branch. Distribuir separadamente WASM, página e bibliotecas nativas conforme o target. Disponibilizar bibliotecas nativas nas Releases com versão, target, arquitetura, integridade e vínculo verificável à revisão e às entradas de build.
- Isolar a validação de código não confiável das etapas com permissão de publicação. Conceder permissões mínimas por etapa, restringir deploy a origens autorizadas e promover o artefato validado. Fixar ações externas por SHA completo de commit e verificar sua procedência. É PROIBIDO publicar credenciais, segredos reais ou dados sensíveis de teste.
