<p align="center">
  <img src="imagens/banner.png" alt="NetSec PhishingCheck: análise de e-mails suspeitos de phishing, no Windows" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/vicentenetwork-sys/NetSec-PhishingCheck-releases?label=vers%C3%A3o&color=0078d4&labelColor=202020" alt="Versão"></a>
  <img src="https://img.shields.io/badge/Windows-10%202004%2B%20%7C%2011%20(x64)-202020?labelColor=1c1c1c" alt="Windows 10 2004 ou mais novo e Windows 11 (x64)">
  <img src="https://img.shields.io/badge/e--mails-.msg%20%C2%B7%20.eml-0078d4?labelColor=1c1c1c" alt="E-mails .msg e .eml">
  <img src="https://img.shields.io/badge/port%C3%A1til-sem%20instalar-202020?labelColor=1c1c1c" alt="Portátil, sem instalar">
  <img src="https://img.shields.io/badge/interface-portugu%C3%AAs-202020?labelColor=1c1c1c" alt="Interface em português">
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇️ Baixar a versão mais recente</b></a> ·
  <a href="#funções">Funções</a> ·
  <a href="#como-usar">Como usar</a> ·
  <a href="#segurança-e-atualizações">Segurança</a>
</p>

O **NetSec PhishingCheck** ajuda quem atende chamados de **e-mail suspeito**. Arraste os e-mails do chamado e receba,
para cada um, o veredito com pontuação, as evidências, os indicadores para bloqueio e o parecer pronto para colar.

## Funções

| Função | O que faz |
|---|---|
| 📥 **Lote de e-mails** | Lê vários `.msg` e `.eml` de uma vez, inclusive e-mails anexados dentro de outro e-mail. |
| ⚖️ **Veredito explicado** | Pontuação de 0 a 100, com os pontos de cada evidência à vista. |
| 🔐 **Autenticação e remetente** | Confere SPF, DKIM e DMARC, divergência entre From, Reply-To e Return-Path, e domínio parecido com o de marcas ou da sua empresa. |
| 🔗 **Links** | Mostra o destino real, desfaz Safe Links e aponta link disfarçado e encurtador. |
| 📎 **Anexos** | Tipo real do arquivo, SHA-256, macros e executáveis, inclusive dentro de ZIP, RAR, 7-Zip e ISO. Nada é executado. |
| 🔳 **QR code** | Lê QR code em imagens, PDF, documentos Office e compactados. |
| 💬 **Texto com IA** | Prepara a pergunta para você colar na IA que preferir (recomendado: IA corporativa) e inclui a resposta no parecer. O app não envia nada. |
| 🧭 **Campanhas** | Marca os e-mails do lote que fazem parte do mesmo ataque. |
| 🚫 **Indicadores para bloqueio** | Domínios, URLs, IPs e hashes por e-mail, com URLs desarmadas (`hxxps://`, `[.]`). |
| 📝 **Parecer** | Texto em tópicos, de cada e-mail e do lote inteiro, com recomendações que você pode editar. |
| 🌐 **Reputação (opcional)** | Consulta o VirusTotal, o urlscan, o AbuseIPDB e a idade do domínio. Vem desligada, e os três primeiros pedem uma chave sua. Os termos da chave gratuita do VirusTotal não permitem uso na rotina de empresa. |

## Como usar

1. Baixe `NetSecPhishingCheck-<versão>-win-x64.zip` em [Releases](../../releases/latest).
2. Descompacte em uma pasta sua, por exemplo `C:\Apps`. Não precisa de instalador nem de administrador.
3. Abra `NetSecPhishingCheck.exe`. O app não tem assinatura digital, então o Windows pode mostrar um aviso na primeira vez:
   confira antes o SHA-256 do zip com o `SHA256SUMS.txt` da release.
4. Arraste os e-mails do chamado para a janela.

O veredito é um apoio à análise e não substitui a decisão de quem atende o chamado.

## Segurança e atualizações

- **O app nunca envia o e-mail nem os anexos.** O texto só vai a uma IA se você mesmo copiar e colar.
  Nenhum link é aberto, nenhum anexo é executado e nada do e-mail é gravado em disco.
- **Reputação:** só domínio, link, IP e o hash dos anexos são consultados, e só se você ligar. Se um link traz um endereço de e-mail, apenas
  o endereço do site é consultado. O app nunca pede análise nova nem envia arquivos.
- **Chaves de API:** ficam cifradas para o seu usuário do Windows.
- **Atualização:** o app pergunta ao GitHub se há versão nova ao abrir e uma vez por dia (dá para desligar). Nada é
  instalado sem o seu clique. O arquivo só é usado se o SHA-256 conferir, e a versão anterior volta se a nova não abrir.

## Licença

Gratuito para uso pessoal e comercial. Não é permitido modificar, fazer engenharia reversa, publicar o código-fonte,
redistribuir com alterações ou vender. Fornecido "no estado em que se encontra", sem garantias. O texto completo está
na tela Sobre do app, e os avisos das bibliotecas usadas, em `Licenses\THIRD-PARTY-NOTICES.txt`.

Desenvolvido por Reginaldo A. Vicente · vicente.network@gmail.com

© 2026 Reginaldo A. Vicente. All rights reserved. This software is free to use. Modification, reverse engineering,
redistribution of altered versions, and use of the source code are prohibited without the author's written permission.
