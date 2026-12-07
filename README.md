<div align="center">

# 💽 Saúde dos Discos

*Verifica a saúde de SSDs, HDs, NVMe e pendrives no Windows e desmascara discos com capacidade falsificada.*

<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"/>
<img src="https://img.shields.io/badge/plataforma-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white" alt="plataforma"/>
<img src="https://img.shields.io/badge/vers%C3%A3o-1.0-2ea44f?style=flat-square" alt="versão"/>
<img src="https://img.shields.io/badge/status-Funcional-f59e0b?style=flat-square" alt="status"/>
<img src="https://img.shields.io/badge/c%C3%B3digo-fechado-6b7280?style=flat-square" alt="código"/>
<img src="https://img.shields.io/badge/feito%20com-IA%20%C2%B7%20Claude-D97757?style=flat-square&logo=claude&logoColor=white" alt="feito com"/>

[*⬇️ Baixar a versão mais recente*](https://github.com/HenriqueAlvesAlmeida/saude-dos-discos/releases/latest)

</div>

<p align="center"><img src="docs/captura-demo.png" alt="Saúde dos Discos" width="820"/></p>

## 💡 Por que este projeto existe

Depois de ter o meu computador hackeado, comprei SSDs novos para recomeçar do zero. Só que eles não passavam de 40 GB: a caixa e o Windows mostravam uma capacidade, mas na prática o disco não aguentava. Eram discos com capacidade falsa. Eu não encontrei uma ferramenta simples, em português, que mostrasse a saúde do disco *e* provasse a fraude - então decidi criar a minha, junto com IA.

## 🎯 Objetivo

Dar a qualquer pessoa, sem conhecimento técnico, um jeito de saber se o disco está saudável, quanto tempo de vida ele ainda tem e se a capacidade anunciada é verdadeira - antes de perder arquivos.

## ✨ O que ele faz

- Lista todos os discos (SSD, HD, NVMe, USB) com selo Saudável / Atenção / Crítico
- Lê o S.M.A.R.T. e o log de saúde NVMe direto do Windows, sem instalar nada
- Vida útil, temperatura, horas ligado e atributos detalhados
- 10 testes, incluindo varredura de setores, velocidade e CHKDSK somente leitura
- *Detector de capacidade falsa*: sondagem sem gravar + prova definitiva gravando e conferindo só no espaço livre (estilo H2testw)
- Alerta quando a capacidade não bate com o modelo ou a identificação é genérica
- Apelidos para os discos, laudo em HTML, histórico em CSV
- Verificação semanal agendada que só avisa quando há problema

## 🛠️ Feito com

<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"/> <img src="https://img.shields.io/badge/.NET%20Framework%204.8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET Framework 4.8"/> <img src="https://img.shields.io/badge/WinForms-0078D4?style=flat-square&logo=windows&logoColor=white" alt="WinForms"/> <img src="https://img.shields.io/badge/WMI-444?style=flat-square" alt="WMI"/> <img src="https://img.shields.io/badge/IOCTL-444?style=flat-square" alt="IOCTL"/> <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell"/>

## 🚀 Como usar

1. Baixe o `SaudeDosDiscos.exe` na aba *Releases*
2. Dê dois cliques e aceite o pedido de administrador (necessário para ler o S.M.A.R.T.)
3. Clique no disco à esquerda para ver a visão geral
4. Na aba *Testes*, escolha *Teste completo* e clique em *Iniciar teste*
5. Desconfia do disco? Rode o teste *Capacidade real (com gravação)*
6. Clique em *Gerar laudo* para salvar ou imprimir o resultado

## ⌨️ Comandos

| Comando | O que faz |
|---|---|
| `SaudeDosDiscos.exe` | Abre o programa normalmente |
| `SaudeDosDiscos.exe /demo` | Modo demonstração com discos fictícios (bom para conhecer o app) |
| `SaudeDosDiscos.exe /agendado` | Verificação silenciosa usada pela tarefa semanal; só avisa se houver problema |

## 📋 Requisitos

- Windows 10 ou 11 (64 bits)
- .NET Framework 4.8 (já vem no Windows)
- Permissão de administrador

## 🔒 Segurança e limites

- Os testes 1 a 9 são somente leitura
- O teste 10 grava apenas no espaço livre, confere e apaga tudo no final - nunca toca nos seus arquivos
- Alguns adaptadores USB e controladoras RAID bloqueiam o S.M.A.R.T.; os testes de leitura e capacidade continuam funcionando

## 🤖 Como foi feito

Este projeto foi criado com *Vibe Coding*: eu defini o problema, descrevi o comportamento esperado, testei e revisei cada versão, e o código foi escrito em parceria com o *Claude*, a IA da Anthropic. As decisões, os testes e a responsabilidade pelo projeto são minhas.

Achou um problema ou tem uma ideia? Abra uma [issue](https://github.com/HenriqueAlvesAlmeida/saude-dos-discos/issues). 🙌

## 🗺️ Histórico e próximos passos

- [x] Versão 0 em PowerShell
- [x] Versão 1.0 em C# com 10 testes e detector de capacidade falsa
- [ ] Testar em NVMe, SSD SATA, HD SATA e USB reais
- [ ] Autoteste interno para NVMe
- [ ] Assinatura digital do executável

## 📄 Licença

Projeto de código fechado: este repositório mostra o que o programa faz e como usar, e o programa pronto fica na aba Releases. Veja [LICENSE](LICENSE).

---
<p align="center"><sub>Feito por <a href="https://github.com/HenriqueAlvesAlmeida">@HenriqueAlvesAlmeida</a> com Vibe Coding + Claude</sub></p>
