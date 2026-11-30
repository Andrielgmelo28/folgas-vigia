# folgas-vigia

Rotina pública que mantém acordado o banco do controle de folgas das lojas Decorart e Sofá Outlet.

A cada 3 horas ela chama a função `manter_ativo` (grava só a hora da visita) e lê as tabelas pela chave pública do site. Se o banco ou o site falharem, o GitHub avisa o dono por e-mail.

O endereço e a chave usados aqui são os mesmos que já aparecem no código do site: a chave pública só permite o que as regras do banco liberam para visitantes (ler o saldo e gravar a hora da visita).

## Controle de frequência

A rotina `frequencia-manter-ativo.yml` faz o mesmo pelo banco do controle de frequência da Artflex, só lendo a tabela `config` a cada 3 horas (a chave pública é a mesma que já está no código do site da frequência).
