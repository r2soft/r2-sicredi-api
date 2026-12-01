## O que muda

<!-- Descreva a mudança e o motivo. -->

## Como testar

<!-- Passos para conferir. -->

## Segurança (Diretriz de Desenvolvimento Seguro)

Autor:
- [ ] Nenhum segredo (senha, token, chave, `.env` real) no código, nos testes ou no histórico
- [ ] Entrada externa validada no servidor
- [ ] Consultas ao banco parametrizadas (nenhum valor concatenado em SQL)
- [ ] Permissão conferida no servidor em cada rota ou ação nova ou alterada
- [ ] Dados pessoais e financeiros fora de log, URL e mensagem de erro
- [ ] Dependência nova ou atualizada: `composer audit` / `npm audit` sem falha alta ou crítica (ou não se aplica)
- [ ] Mexe em autenticação, permissão, cobrança, Asaas/bancos ou criptografia? Se sim, revisor é o Héliton ou o Ricardo e o risco está descrito acima

Revisor (outra pessoa, não o autor):
- [ ] Revisei o diff inteiro e o checklist acima
- [ ] Aprovei no GitLab antes do merge
