# Talo

Talo connects Claude to your Talo Pay account. Ask in plain language for your available ARS balance, your payments and the bank transfers you received, or look up customers, team members and storefronts. Talo is available to Talo merchants in Argentina.

The plugin adds one connector, the Talo MCP server at `https://mcp.talo.com.ar`. It has no skills, commands, hooks or local code of its own.

## Read-only by default

When you connect Talo, you choose how long Claude can read your account: 7, 30, 90 or 365 days. Reads work right away. Changes need your confirmation in Talo:

1. When you ask for a change, such as a new payment link, Talo answers with a link to the Talo platform.
2. Open the link and confirm. Talo asks you to sign in first, and to verify your second factor if Talo asks for one.
3. Back in Claude, ask for the change again. More changes work without a new confirmation for up to one hour.

If Talo does not confirm a change in time, Claude tells you that it may have been applied. Check the record in Talo before you try again, so the change is not made twice.

Talo never moves money from a conversation. It cannot withdraw money, send transfers or refunds, or change your withdrawal accounts or credentials. For those actions it links you to the right page of the Talo platform. Giving a customer a new alias or CVU is a change like the others, so it needs your confirmation in Talo.

## Install

- **Claude and Cowork:** add Talo from the plugin directory in **Customize > Plugins**. Then open the plugin, select **Connectors**, connect Talo and sign in with your Talo account.
- **Claude Code:** Claude Code loads the plugins you added on claude.ai. To install it in Claude Code alone, run `/plugin install talo --marketplace talo-pay/claude-plugin`, or run `/plugin marketplace add talo-pay/claude-plugin` and then `/plugin install talo@talo-pay`. Run `/mcp`, select the Talo server and sign in.

You sign in on Talo's own pages and approve the access that Claude gets. Every request runs with your Talo user and role. To disconnect, remove the connector or the plugin. An owner can also revoke Claude's access in Talo, under **Apps > Credenciales > Agentes de IA**.

## Examples

- "¿Cuánto saldo tengo disponible en pesos en Talo?"
- "Mostrame mis últimos 5 cobros en Talo y su estado."
- "¿Qué transferencias recibí en Talo desde el lunes?"
- "Creá un link de pago de 15.000 pesos por la seña del pedido 1001."
- "¿Dónde cambio la cuenta a la que Talo me retira la plata?"

## Troubleshooting

- **Claude asks you to connect Talo again.** The read access you chose has ended, or an owner revoked it. Connect again from the connector or with `/mcp`.
- **A change answers with a link again.** Your last confirmation ended, after one hour at most or when your Talo session ended. Open the new link and confirm.
- **The confirmation link has expired.** Links last 15 minutes. Ask for the change again to get a new one.
- **A change says that it may have been applied.** Check the record in Talo before you try again.

## Data

Claude sends each tool call and its arguments, such as a date range or a payment amount, to `mcp.talo.com.ar`. The server calls the Talo API with your permissions and returns the result to Claude. The plugin stores nothing itself, and Claude keeps your sign-in. Talo handles your data under its [privacy policy](https://talo.com.ar/privacy-policy).

## Support

See [talo.com.ar/mcps/talo](https://talo.com.ar/mcps/talo). The Talo name and logo are trademarks of Talo.
