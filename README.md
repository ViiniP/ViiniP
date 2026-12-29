![Vinícius Pinheiro | Suporte técnico, sistemas, banco de dados e testes de software](./capa.png)

**Busco uma oportunidade em suporte técnico e TI.** Gosto de entender o que a pessoa tentou fazer, reproduzir o problema e explicar como conferir se a solução funcionou.

[**Conversar pelo LinkedIn ↗**](https://www.linkedin.com/in/vin%C3%ADcius-pinheiro-86b48a226/) &nbsp; · &nbsp; [Ver um diagnóstico passo a passo](./diagnostico.md)

## Projetos em destaque

| Projeto | O que você pode conferir |
| :--- | :--- |
| **[Portal SI](https://github.com/ViiniP/portal-si)** | Por que um editor consegue criar um texto, mas só um administrador pode publicá-lo? Veja as [regras de acesso](https://github.com/ViiniP/portal-si/blob/main/app/helpers/auth.php) do portal em PHP e PostgreSQL. |
| **[OrangeHRM](https://github.com/ViiniP/automacao-playwright-orangehrm)** | [Três testes em Playwright e TypeScript](https://github.com/ViiniP/automacao-playwright-orangehrm/blob/main/tests/orangeHrm.spec.ts) verificam falhas de login, campos obrigatórios e a busca de um funcionário após o cadastro. |
| **[ZenMotion](https://github.com/ViiniP/zenmotion)** | O que acontece quando a rede cai? O app em React Native mantém o histórico no celular e [confere os registros](https://github.com/ViiniP/zenmotion/blob/master/src/services/sessionsApi.ts) antes de reenviá-los. |
| **[Zingen](https://github.com/ViiniP/Zingen)** | [Abra a demonstração](https://viinip.github.io/Zingen/#pricing) e compare a seção de planos no celular e no computador. A página usa HTML e CSS responsivo. |

### Diagnóstico de uma conversão incorreta

Ao selecionar libra, o símbolo mudava para £, mas o valor continuava igual ao do euro. A opção de libra usava a taxa errada. Com a [correção](https://github.com/ViiniP/conversor-de-moedas/commit/7ec8465f92757d109d80c45757737c328b4ebd8f), **10 libras passaram de R$ 58,60 para R$ 68,30** no exemplo de taxas fixas.

[Reproduzir o teste no navegador ↗](https://viinip.github.io/conversor-de-moedas/)
