<div align="center">

<img src="https://raw.githubusercontent.com/Danpazexe/PazConcept-web/main/public/logo-pc.png" alt="PazConcept" width="120" />

# PazConcept

### Sistemas · Design · Comunicação

Software sob medida para negócios que ainda são tocados<br/>em planilha, caderno e conversa de WhatsApp.

[![site](https://img.shields.io/badge/pazconcept.com.br-6d28d9?style=for-the-badge)](https://www.pazconcept.com.br)
[![instagram](https://img.shields.io/badge/@pazconcept-3f0f6e?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/pazconcept)
[![e-mail](https://img.shields.io/badge/falar_com_a_gente-1f1235?style=for-the-badge&logo=gmail&logoColor=white)](mailto:conceptpaz@gmail.com)

</div>

---

## O problema, sempre o mesmo

Consultório de nutrição, personal trainer, oficina mecânica: negócios diferentes com a mesma dor. O trabalho acontece em dois lugares que não se falam — o que foi **combinado** vive numa planilha, e o que foi **feito** acontece no mundo e some no mesmo instante.

No fim do mês ninguém sabe dizer com precisão quem voltou, quem sumiu, o que evoluiu e quanto entrou.

Os sistemas abaixo ligam essas duas pontas, cada um no vocabulário do seu ofício.

---

## Os sistemas

### PerformX — para personal trainer

Você monta a ficha. O aluno abre o app e executa com o cronômetro de descanso rodando. Cada série registrada volta como histórico, progressão de carga e alerta de quem parou de aparecer.

<table>
<tr>
<td width="50%"><img src="capturas/painel-ficha.webp" alt="Montagem da ficha de treino" /></td>
<td width="50%"><img src="capturas/painel-dashboard.webp" alt="Painel do profissional" /></td>
</tr>
<tr>
<td align="center"><sub>A ficha, no painel do profissional</sub></td>
<td align="center"><sub>O dia de trabalho em uma tela</sub></td>
</tr>
</table>

<table>
<tr>
<td width="33%"><img src="capturas/aluno-execucao.webp" alt="Execução do treino no app" /></td>
<td width="33%"><img src="capturas/aluno-fadiga.webp" alt="Mapa de fadiga muscular" /></td>
<td width="33%"><img src="capturas/aluno-constancia.webp" alt="Constância do aluno" /></td>
</tr>
<tr>
<td align="center"><sub>Execução, com descanso cronometrado</sub></td>
<td align="center"><sub>Onde o corpo ainda está pagando o treino</sub></td>
<td align="center"><sub>Constância, sem enfeite</sub></td>
</tr>
</table>

> Funciona sem sinal. O que foi registrado no subsolo da academia entra numa fila local e sobe quando a rede volta.

### DietSpace — para consultório de nutrição

Pacientes, anamnese, avaliação, plano alimentar, agenda e app do paciente. Em uso.

### MecanicaOS — para oficina mecânica

Do check-in do veículo à próxima revisão. Em desenvolvimento.

---

## Como são construídos

Não são projetos avulsos. Os três nascem de uma base comum e herdam as mesmas decisões de arquitetura, design e segurança — o que se aprende num, os outros ganham.

| | |
|---|---|
| **Aplicação** | Next.js 16 (App Router, Server Actions) · TypeScript |
| **Dados** | PostgreSQL com Prisma · migrações em expande/contrai, nunca destrutivas |
| **Interface** | Tailwind v4 com design tokens em `@theme` · nenhuma cor escrita à mão dentro de componente |
| **Acesso** | Auth.js v5 · escopo por estabelecimento, reconferido no banco a cada consulta |
| **Celular** | PWA com fila offline e notificação |
| **Garantia** | Playwright ponta a ponta · trilha de auditoria de tudo que muda a base |

---

## Três coisas que não são negociáveis

**Dado de saúde é dado sensível.**
Anamnese, lesão e medicamento entram sob a LGPD com o peso que a lei dá (art. 11). Existe eliminação a pedido do titular, ela é definitiva, e emite comprovante do que saiu e do que a lei obriga a manter — porque um comprovante que não diz o que ficou não prova nada.

**A tela nunca promete o que o servidor vai negar.**
Botão escondido não é trava. A trava é do servidor; a tela apenas explica o motivo.

**Contraste se mede, não se avalia no olho.**
Todo token de cor carrega a razão medida ao lado da definição. Cor que reprova AA não vira texto — vira superfície.

---

<div align="center">

**Precisa de um sistema assim para o seu negócio?**

[conceptpaz@gmail.com](mailto:conceptpaz@gmail.com) · [pazconcept.com.br](https://www.pazconcept.com.br)

<sub>As capturas são telas reais do produto, com dados de demonstração.</sub>

</div>
