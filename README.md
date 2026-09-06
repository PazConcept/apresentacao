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

### <img src="capturas/dietspace-icon.png" width="22" align="top" /> DietSpace — para consultório de nutrição

Da anamnese ao plano na mão da paciente: avaliação completa, plano alimentar com alimentos brasileiros, agenda que lembra pelo profissional e documentos com a marca do consultório. Feito para o atendimento presencial.

<table>
<tr>
<td width="68%"><img src="capturas/dietspace-desktop.jpg" alt="Página do DietSpace no computador" /></td>
<td width="32%"><img src="capturas/dietspace-mobile.jpg" alt="Página do DietSpace no celular" /></td>
</tr>
<tr>
<td align="center" colspan="2"><sub>A página do DietSpace — o consultório inteiro numa tela só</sub></td>
</tr>
</table>

**Em uso.**

---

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

**Em desenvolvimento.**

---

### MecanicaOS — para oficina mecânica

Gestão do fluxo da oficina, do check-in do veículo à lembrança da próxima revisão.

**Em desenvolvimento.**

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

<sub>As imagens do PerformX são telas reais do sistema, com dados de demonstração.<br/>
As do DietSpace são a página do produto.</sub>

</div>
