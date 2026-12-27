# Service Desk Simulator — Treino Prático de Atendimento N1

Registro prático de treino em atendimento de suporte N1 na plataforma [ServiceDesk Simulator](https://servicedesk-simulator.com), que simula a rotina real de um service desk: fila de chamados, chat com o usuário, ferramentas de diretório, monitoramento e acesso remoto, e documentação de cada atendimento.

Este projeto complementa meu [laboratório de GLPI](https://github.com/jopedro741-cyber/glpi-service-desk-lab): lá eu montei o ambiente (departamentos, grupos N1/N2, categorias, SLA e base de conhecimento); aqui eu mostro o atendimento em si — triagem, comunicação com o usuário, troubleshooting e fechamento documentado.

**Status:** em andamento · **Início:** 20/12/2026 · **Total:** 21 chamados resolvidos · 378 pontos · nível Prata (372 para Ouro) · ranking global #11.605 · certificado First Line Support concluído · próximo certificado Fundações de Suporte de TI em 21/50 · precisão 95% · 4h38m registradas · **Autor:** João Pedro Ferreira da Silva — estudante de Análise e Desenvolvimento de Sistemas (UniUnica), buscando vaga de suporte N1 / service desk.

> **Certificado First Line Support concluído** — 21 chamados resolvidos no ServiceDesk Simulator, com 95% de precisão e 378 pontos (nível Prata). Os chamados cobrem rede, hardware, acesso e software, incluindo um caso de pedido de acesso elevado sem confirmação do RH, escalado para a equipe de segurança em vez de concedido.

## Sessão 1 — 20/12/2026

Primeira sessão após o módulo "kit de boas-vindas" (diferença entre incidente, requisição e problema; mapa das ferramentas do simulador e o que cada uma representa num service desk real: Diretório/ADUC, monitoramento, acesso remoto e implantação de computador).

**Resultado: 5 chamados resolvidos** (2 críticos, 2 altos, 1 médio) · 151 pontos · nível Bronze.

### Destaques

#### 1. INC0012858 — Andar inteiro sem internet (Crítico, +30)
Usuário relatou falta de internet; a triagem de escopo ("é só com você ou o andar inteiro?") mostrou que era o 3º andar todo. Causa: switch fora do ar, reiniciado e confirmado com o usuário antes do fechamento.
*O que mostra:* abertura identificada, confirmação de escopo, aviso durante a espera e validação com o usuário antes de fechar.

![INC0012858 — chamado e chat](prints/inc0012858-mike-chamado-chat.png)

#### 2. INC0012871 — PC que não liga (Crítico, +34)
Troubleshooting passo a passo pelo chat: tomada, fonte de alimentação, notebook/desktop, até concluir pela substituição do equipamento — com endereço de entrega, confirmação do substituto e devolução do antigo.
*O que mostra:* diagnóstico por eliminação e condução completa do processo de troca.

![INC0012871 — chamado e chat](prints/inc0012871-quinn-chamado-chat.png)

#### 3. INC0012855 — Senha expirada pós-férias (Alto, +20)
Abertura empática, verificação de identidade, senha temporária e orientação para troca, com confirmação de acesso.
*O que mostra:* fluxo correto de reset de senha com verificação de identidade. (Código de verificação borrado no print.)

![INC0012855 — chamado](prints/inc0012855-maria-chamado-1.png)
![INC0012855 — chat com código borrado](prints/inc0012855-maria-chat-borrado.png)

### Demais chamados da sessão

| Chamado | Tipo | O que foi praticado |
|---|---|---|
| VPN desconectada derrubando unidade de rede (Sarah) | Rede / acesso remoto | Diagnóstico clássico de home office: VPN x unidade mapeada |
| Transferência de departamento (Tom) | Processo / acesso | Concessão do acesso novo **e remoção do acesso antigo** — revogação é parte da segurança |

> Aprendizado registrado da sessão: nunca pedir credenciais ao usuário — a verificação de identidade se faz sem solicitar a senha dele.

## Sessão 2 — 21/12/2026

**Resultado: 5 chamados resolvidos** (1 crítico, 4 altos) · +61 pontos · total 212 pontos, nível Bronze, sequência de 2 dias.

| Chamado | Problema | Como foi resolvido |
|---|---|---|
| NET17978110764500 — Zara Ahmed (Crítico, +3) | Wi-Fi caindo | Queda geral do provedor; conexão voltou sozinha e foi confirmada com a usuária |
| NET17978110732591 — Dominik Varga (Alto, +15) | VPN desconectada, sem acesso a nada | Acesso remoto, limpeza do cache da VPN via cmd, reinício e teste com o usuário |
| INC0012865 — Kevin Park (Alto, +20) | Relógio errado após mudança de horário | Fuso corrigido de Eastern para Central e localização automática desativada, com confirmação |
| NET17978110975242 — Owen Callahan (Alto, +3) | Internet totalmente fora | Queda geral; voltou sem intervenção e foi confirmada com o usuário |
| INC0012870 — Dorothy Martinez (Alto, +20) | Nenhuma impressora do escritório funcionava | Servidor de impressão PRINT01 degradado, reiniciado e validado com teste de impressão |

Prints de ticket e chat de cada chamado na pasta `prints/` (o do Dominik Varga fica fora dos prints porque o chat mostra a senha da máquina dele).

![INC0012870 — chamado e chat](prints/inc0012870-dorothy-martinez-chamado-chat.png)
![INC0012865 — chamado e chat](prints/inc0012865-kevin-park-chamado-chat.png)

 Destaques técnicos da sessão: VPN com cache limpo via cmd e servidor de impressão reiniciado com validação.

## Sessão 3 — 23 e 24/12/2026

**Resultado:** 5 chamados novos · total 314 pontos, nível Prata (436 para Ouro) · ranking global #13.671 · 17/20 para o certificado First Line Support (faltam 3) · precisão 92% · tempo médio 12 min

| Data | Chamado | Pontos | Como foi conduzido |
|---|---|---|---|
| 23/12/2026 | WiFi desconectando | +10 | Conexão já estável ao contatar; confirmação registrada |
| 23/12/2026 | VPN | +15 | Limpeza de cache pelo cmd (`ipconfig /flushdns`), reinício e confirmação |
| Sessão 3 | Acesso de gerente — INC422665 | +18 | Acesso elevado não concedido sem validação; chamado escalado para a equipe de segurança (ver destaque abaixo) |
| 24/12/2026 | WiFi | +10 | Conexão voltou sozinha; orientação registrada |
| 24/12/2026 | VPN | +15 | Limpeza de cache, reinício e confirmação |

### Destaque — INC422665: acesso de gerente e escalação para segurança

A usuária pediu acesso de gerente alegando uma promoção confirmada pelo RH. Antes de liberar qualquer acesso elevado, avisei que verificaria com o RH e com o gerente direto dela. O gerente direto não sabia da promoção e o RH não confirmou. Sem confirmação por canal autorizado, o acesso não foi concedido e o chamado foi escalado para a equipe de segurança.

**Aprendizado:** privilégio mínimo sempre; urgência não substitui validação. A solução esperada pelo simulador era conceder o acesso — a conduta real, diante de uma promoção não confirmada, foi escalar.

Os prints desta sessão ainda não foram publicados: os capturados trazem nome, e-mail e ramal do solicitante fictício e serão incluídos depois do borrão desses dados.

### Aprendizados da rodada

- Chamado que já chega funcionando exige confirmação com o usuário, registro da causa provável e orientação sobre o que fazer se voltar.
- Acesso elevado exige confirmação por canal autorizado — nunca só pela palavra de quem pede.
- A repetição do roteiro de VPN (limpeza de cache, reinício e confirmação) virou procedimento dominado.

## Sessão 4 — 26 e 27/12/2026

**Resultado:** 4 chamados novos · total 21 chamados resolvidos · 378 pontos, nível Prata (372 para Ouro) · ranking global #11.605 · certificado First Line Support concluído · próximo certificado Fundações de Suporte de TI em 21/50 · precisão 95% · 4h38m registradas

| Chamado | Tipo |
|---|---|
| Segundo monitor com tela preta | Hardware |
| Botões do mouse | Hardware |
| Calendário sem sincronizar | Software |
| Impressora com luz de papel emperrado | Hardware |

## O que pratico aqui

- Triagem e classificação: incidente x requisição x problema
- Confirmação de escopo e impacto antes de agir
- Comunicação com o usuário: abertura identificada, linguagem simples, confirmação antes de fechar
- Troubleshooting de acesso, rede (VPN, switch), hardware e processo
- Documentação da resolução: o que foi feito e como foi verificado

## Próximos passos

- [x] Sessão 2: print do ticket + print do chat em cada chamado, antes de fechar
- [x] Certificado First Line Support concluído (21 chamados resolvidos)
- [ ] Próximo certificado: Fundações de Suporte de TI (21/50)
- [ ] Meta de 372 pontos para o nível Ouro (atual: 378 pontos, nível Prata)
- [ ] Publicar os prints da Sessão 3 após borrar nome, e-mail e ramal do solicitante fictício
