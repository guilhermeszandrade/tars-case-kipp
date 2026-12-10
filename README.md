# TARS HUB — TARS, CASE & KIPP

Hub pessoal de inteligência artificial, desenvolvido com foco em Rust, arquitetura modular e compatibilidade com Windows 11 e Linux.

O objetivo é reunir diferentes agentes de IA em um único aplicativo desktop. Cada agente terá uma função, personalidade, contexto e permissões próprios. O sistema deverá permitir o uso de modelos locais e APIs externas, com gerenciamento de disponibilidade e troca automática entre provedores quando houver limites ou falhas.

> **Status:** fase inicial de desenvolvimento. O ambiente Rust foi configurado e o primeiro programa Rust (`Hello, world!`) foi compilado e executado com sucesso. A arquitetura descrita neste documento é o planejamento do projeto; os módulos ainda serão implementados gradualmente.

## Objetivos

- Construir um aplicativo desktop para Windows 11 e Linux.
- Utilizar Rust como linguagem principal do núcleo.
- Disponibilizar três agentes inspirados nos robôs de *Interestelar*: TARS, CASE e KIPP.
- Integrar modelos locais e APIs de IA, priorizando opções gratuitas.
- Criar um roteador de modelos (*Model Router*) para selecionar provedores e realizar fallback quando houver indisponibilidade, limites de uso ou erros.
- Implementar memória e contexto por agente e por usuário.
- Permitir interação por microfone e respostas em voz.
- Separar usuários, dados, permissões e históricos.

## Agentes planejados

| Agente | Responsabilidade planejada |
|---|---|
| **TARS** | Assistente principal, comunicação versátil e coordenação dos outros agentes. |
| **CASE** | Análise, raciocínio, matemática, ciências, tecnologia e resolução de problemas. |
| **KIPP** | Organização de informações, documentos, projetos, resumos e recuperação de conhecimento. |

As personalidades são inspiradas nos personagens, mas serão implementadas por instruções, configurações e contextos próprios. Os agentes não dependem de um modelo específico: o provedor poderá ser alterado pelo núcleo.

## Arquitetura tecnológica planejada

| Camada | Tecnologia prevista | Finalidade |
|---|---|---|
| Núcleo | Rust | Orquestração, regras de negócio e segurança. |
| Aplicativo desktop | Tauri 2 | Integração do núcleo Rust com a interface desktop. |
| Interface | React + TypeScript | Telas e interação com o usuário. |
| Persistência | SQLite | Usuários, configurações, histórico e metadados de memória. |
| Modelos locais | Ollama | Execução de modelos no computador. |
| APIs externas | Provedores como Gemini e OpenRouter | Acesso a modelos hospedados. |
| Reconhecimento de voz | Whisper.cpp (a avaliar) | Converter fala em texto. |
| Síntese de voz | Piper ou alternativa (a avaliar) | Converter respostas em áudio. |

As tecnologias de voz e os provedores são escolhas iniciais a avaliar durante a implementação. Disponibilidade, licenças, requisitos e limites gratuitos deverão ser verificados antes da integração.

## Roteamento de modelos

O *Model Router* deverá:

1. Receber a solicitação do agente.
2. Identificar os modelos permitidos para aquele agente e usuário.
3. Verificar disponibilidade, limites conhecidos, erros e configuração de prioridade.
4. Tentar o próximo provedor elegível quando o atual estiver indisponível ou atingir um limite.
5. Registrar o provedor utilizado e o motivo de eventual fallback.

O fallback não deve habilitar cobrança automaticamente. Modelos pagos deverão permanecer desativados, a menos que o administrador os autorize explicitamente. Limites gratuitos podem mudar conforme o provedor; portanto, o sistema não poderá prometer uso ilimitado.

## Perfis e segurança

O projeto prevê dois níveis de acesso:

### OWNER — administrador

- Acesso administrativo ao hub.
- Gerenciamento de agentes, provedores, modelos e configurações.
- Administração de usuários, permissões e políticas.
- Acesso aos próprios históricos e memórias.
- Autorização explícita para ferramentas e ações sensíveis.

### STUDENT — perfil educacional infantil

Perfil destinado à irmã do administrador, atualmente com 6 anos. Deverá oferecer experiências educativas adequadas à idade, com linguagem simples e proteções reforçadas.

Restrições planejadas:

- Sem acesso às configurações administrativas, credenciais ou APIs.
- Sem acesso aos arquivos, conversas e memórias privadas do OWNER.
- Sem execução de comandos, instalação de programas, compras ou pagamentos.
- Sem acesso irrestrito à internet ou a ferramentas externas.
- Restrições de conteúdo e ferramentas aplicadas pelo núcleo, não apenas por instruções enviadas ao modelo.
- Histórico e dados separados por usuário.

As proteções deverão ser implementadas e testadas em camadas. Respostas geradas por IA não devem ser consideradas seguras apenas por causa de um prompt. O uso por uma criança exige supervisão adequada de um responsável.

## Estrutura planejada

A estrutura será criada conforme os módulos forem implementados. A organização pretendida para o núcleo é:

```text
tars-case-kipp/
├── README.md
└── tars-core/
    ├── Cargo.toml
    ├── Cargo.lock
    ├── src/
    │   ├── main.rs
    │   ├── agents/
    │   ├── providers/
    │   ├── router/
    │   ├── security/
    │   ├── memory/
    │   ├── voice/
    │   └── database/
    └── target/             # arquivos gerados; não versionar
```

A interface Tauri/React será adicionada em uma etapa posterior. A estrutura acima representa o destino planejado, não necessariamente todos os diretórios já existentes.

## Pré-requisitos de desenvolvimento

### Windows 11

- Rust estável instalado por meio do Rustup.
- Toolchain `stable-x86_64-pc-windows-msvc`.
- Microsoft C++ Build Tools com o workload **Desktop development with C++**.
- MSVC Build Tools para x64/x86.
- Windows SDK.
- Node.js e npm serão necessários quando a interface Tauri/React for criada.
- Git.

### Verificar o Rust

No PowerShell:

```powershell
rustc --version
cargo --version
rustup show
```

### Executar o núcleo atual

O primeiro projeto Rust está em `tars-core/`.

```powershell
cd tars-core
cargo run
```

No estágio inicial, a saída esperada é:

```text
Hello, world!
```

O Cargo compila o programa e executa o binário. Os artefatos de compilação são armazenados no diretório `target/`.

## Plano de desenvolvimento

1. **Ambiente e projeto Rust:** configurar ferramentas e validar a compilação inicial.
2. **Núcleo e módulos:** organizar o código e criar o gerenciador de agentes.
3. **Agentes:** registrar TARS, CASE e KIPP com suas configurações.
4. **Persistência:** adicionar SQLite e modelos de dados.
5. **Autenticação e autorização:** implementar OWNER e STUDENT, com isolamento de dados.
6. **Provedores:** criar uma interface comum para APIs e modelos locais.
7. **Model Router:** implementar prioridade, limites, fallback e bloqueio de cobrança não autorizada.
8. **Memória:** criar contexto e memória controlados por agente e usuário.
9. **Voz:** integrar reconhecimento e síntese de fala.
10. **Aplicativo desktop:** adicionar Tauri 2 e a interface React/TypeScript.
11. **Testes e segurança:** validar permissões, isolamento, falhas de provedores e comportamento dos agentes.
12. **Multiplataforma:** validar builds e funcionamento no Windows 11 e Linux.

Cada etapa deverá ser implementada e testada antes de avançar para a seguinte.

## Princípios do projeto

- **Modularidade:** agentes, provedores, memória, voz e segurança devem ter responsabilidades separadas.
- **Independência de provedor:** a personalidade e o contexto dos agentes não devem depender de um modelo específico.
- **Privacidade:** credenciais não devem ser commitadas; dados e históricos devem respeitar o isolamento entre usuários.
- **Segurança por padrão:** ferramentas e ações devem exigir permissões explícitas.
- **Transparência de uso:** registrar provedor, consumo conhecido, limites e falhas.
- **Portabilidade:** manter o núcleo compatível com Windows e Linux sempre que possível.

## Segurança de credenciais

Não coloque chaves de API, senhas, tokens ou outros segredos no código, no `README.md` ou no Git. Quando a integração com provedores for implementada, as credenciais deverão ser armazenadas fora do repositório, com proteção apropriada ao sistema operacional.

## Licença

O TARS HUB é um projeto de código-fonte disponível (*source-available*), distribuído sob os termos da **[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/)**.

Essa licença permite que a comunidade:

- Consulte e estude o código-fonte.
- Modifique o projeto e crie versões derivadas.
- Compartilhe cópias e modificações gratuitamente.

**Restrições:**

- O uso comercial por terceiros não é permitido, conforme os termos da licença.
- As redistribuições devem preservar os avisos de direitos autorais e a licença.
- Algumas instituições, incluindo organizações educacionais e governamentais, possuem permissões específicas previstas na licença.

**Titular dos direitos autorais:** Guilherme Souza Andrade.

O objetivo é disponibilizar o TARS HUB gratuitamente para a comunidade, incentivando o aprendizado, a colaboração e a evolução do projeto sem autorizar sua exploração comercial por terceiros.

> **Observação:** a PolyForm Noncommercial não é uma licença reconhecida como *Open Source* pela Open Source Initiative (OSI), pois restringe usos comerciais. Portanto, o TARS HUB é um projeto *source-available*, e não formalmente *open source*.