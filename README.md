# Virtux Desk

Software de acesso remoto da **Virtux Tech**, feito para o suporte técnico interno da empresa. Conecta o técnico ao computador do cliente ou do colaborador com rapidez, usando servidor próprio da Virtux, sem depender de serviços de terceiros.

## O que ele faz

- Controle remoto completo, com liberação do usuário no outro lado ou com senha permanente, conforme o caso de atendimento
- Várias sessões remotas ao mesmo tempo
- Transferência de arquivos de qualquer tipo e tamanho, nos dois sentidos
- Chat dentro da sessão, troca de monitor, terminal e gravação de sessão
- Área de transferência compartilhada entre os dois computadores
- Cliente e servidor sob controle da Virtux: os dados da sessão não passam por servidores de fora

## Instalação

Baixe o instalador **VirtuxDesk-Setup.exe** na release oficial:

https://github.com/virtuxtech/VirtuxDesk/releases/tag/setup-design-rea

O instalador roda em quatro etapas, já instala o serviço do Windows e deixa o programa pronto para uso, apontando para o servidor da Virtux. Sistema: Windows 10 ou 11, 64 bits.

## Uso

O Virtux Desk é uma ferramenta **interna** da Virtux Tech, distribuída apenas para a equipe e para os computadores atendidos por ela. Não é um produto à venda nem um serviço aberto ao público.

## Desenvolvimento

- Interface em Flutter e núcleo em Rust
- A branch `design/virtux-rea` concentra a identidade visual, a tela inicial, a barra de sessão e o instalador atuais
- As builds são geradas pelos workflows deste repositório e publicadas nas releases

## Base e licença

O Virtux Desk tem como base o projeto de código aberto [RustDesk](https://github.com/rustdesk/rustdesk), modificado a fundo pela Virtux Tech em identidade visual, instalador, configurações padrão, servidor e comportamento. O código é licenciado sob a **AGPL-3.0**, a mesma licença do projeto original. Créditos ao projeto RustDesk e aos seus contribuidores.

---

Virtux Tech, desde 1989. Suporte técnico e tecnologia para empresas.
