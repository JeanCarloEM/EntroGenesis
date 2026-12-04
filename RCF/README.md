# RCF — EntroGenesis

Especificação normativa de pré-implementação do núcleo criptográfico mnemônico, da derivação indexável de senhas e artefatos multirrede e da aplicação web.

[Autoridade e precedência](fundamentos.md#f-01) · [Pendências técnicas](#pendencias-tecnicas) · [Referências técnicas](#referencias-tecnicas)

| Módulo | Domínio |
|---|---|
| [Núcleo — conceitos e fundamentos](fundamentos.md) | Invariantes, modelo de ameaça, sigilo, contratos funcionais e retrocompatibilidade. |
| [Núcleo — implementação](nucleo.md) | Formatos, geração, SSS, alfabetos, KDF, perfis externos, Rust e interfaces. |
| [UI — aplicação web](ui.md) | Fluxos, [prototipagem](ui.md#u-02), interação, frontend e ajuda contextual. |
| [Estrutura do repositório](repositorio.md) | [Separação Núcleo/UI](repositorio.md#r-01), organização, dependências, builds e distribuição. |
| [Verificação](verificacao.md) | [Testes automatizados](verificacao.md#v-01), evidências de entrega e integridade documental. |

**Avaliações técnicas informativas.** [Diceware de 30 palavras, usabilidade e segurança até 2056](avaliacoes/diceware-30-palavras.md).

<a id="pendencias-tecnicas"></a>
## Pendências técnicas

- **[Parâmetros dos perfis externos](nucleo.md#n-08).** Quais revisões, comprimentos, variantes e parâmetros concretos serão congelados nos vetores de cada perfil e quais versões das carteiras de referência serão verificadas?
- **[Representações do segredo](nucleo.md#n-01).** Qual revisão e digest da wordlist, gramática textual, canonicalização e [disposição dos formatos e envelopes](nucleo.md#n-02) serão congelados?
- **[Geração qualificada](nucleo.md#n-03).** Qual é a meta de min-entropia do [perfil de 30 palavras](fundamentos.md#f-03)? Quais fontes, hipóteses, construção de combinação, tratamento de amostras e evidências por target e perfil sustentarão a garantia e como ela será representada no retorno?
- **[Formato dos fragmentos](nucleo.md#n-04).** Quais convenções do campo, disposição binária e tamanho do identificador comporão o perfil?
- **[Perfil de derivação](nucleo.md#n-07).** Quais codificações de índice e contexto, [unidade Unicode e normalização](nucleo.md#n-05), parâmetros normativos de contador e saída, expansão e mapeamento de amostras definirão os vetores?

<a id="referencias-tecnicas"></a>
## Referências técnicas

- EFF, wordlist longa e geração Diceware. [Wordlist longa oficial](https://www.eff.org/files/2016/07/18/eff_large_wordlist.txt), [Dice-Generated Passphrases](https://www.eff.org/dice)
- NIST, estimativas pós-quânticas. [PQC FAQs](https://csrc.nist.gov/projects/post-quantum-cryptography/faqs)
- NIST, fontes, geradores, condicionamento e interpretação de entropia. [SP 800-90A](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final), [SP 800-90B](https://csrc.nist.gov/pubs/sp/800/90/b/final), [SP 800-90C](https://csrc.nist.gov/pubs/sp/800/90/c/final), [IR 8427](https://csrc.nist.gov/pubs/ir/8427/final)
- W3C, contrato de `getRandomValues` e limites da garantia de entropia. [Web Cryptography API](https://www.w3.org/TR/2017/REC-WebCryptoAPI-20170126/#Crypto-method-getRandomValues)
- NIST e IETF, SHA-3, HMAC, KDF em modo contador e KMAC. Verificar a sucessão de FIPS 198-1 pela SP 800-224 na fonte oficial. Minuta pública não tem força de norma final. [FIPS 202](https://csrc.nist.gov/pubs/fips/202/final), [FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final), [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104#section-2), [publicações de MAC/HMAC](https://csrc.nist.gov/projects/message-authentication-codes/publications), [SP 800-108 Rev. 1 Update 1](https://csrc.nist.gov/pubs/sp/800/108/r1/upd1/final), [SP 800-185](https://csrc.nist.gov/pubs/sp/800/185/final)
- Shamir, compartilhamento com limiar, e especificação comparativa de fragmentos mnemônicos. [How to Share a Secret](https://doi.org/10.1145/359168.359176), [SLIP-0039](https://github.com/satoshilabs/slips/blob/master/slip-0039.md)
- Especificação mnemônica e documentação oficial do ecossistema TRON. [BIP-39](https://bips.dev/39/), [Wordlists do BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039/bip-0039-wordlists.md), [TRON Wallet Developer Guide](https://developers.tron.network/docs/wallet-developer-guide)
- Documentação de importação das carteiras de referência. [Sparrow Wallet](https://sparrowwallet.com/docs/quick-start.html), [MetaMask](https://support.metamask.io/pt-br/configure/wallet/importing-a-seed-phrase-from-another-wallet-software-derivation-path/), [TronLink](https://support.tronlink.org/hc/en-us/articles/5982285631769-How-to-Import-Your-Account-in-TronLink-Wallet-Extension)
- IETF, codificações, JSON e referências para KDFs alternativas. [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648), [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259), [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869), [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106)
- Unicode Consortium, normalização e segmentação. [UAX #15](https://www.unicode.org/reports/tr15/), [UAX #29](https://www.unicode.org/reports/tr29/)
- GitHub, publicação de artefatos estáticos e segurança de CI. [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages), [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
