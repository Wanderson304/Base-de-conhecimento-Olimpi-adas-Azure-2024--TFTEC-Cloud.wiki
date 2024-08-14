**Ferramentas**

[KEEPASS](https://github.com/Wanderson304/Base-de-conhecimento-Olimpi-adas-Azure-2024--TFTEC-Cloud/issues/13) - Confre de senhas<br>
[bitwarden](https://bitwarden.com/products/personal/) - Gestão de senhas - Vários recursos - Cofre de senhas<br>
[DNS Lookup](https://github.com/Wanderson304/Base-de-conhecimento-Olimpi-adas-Azure-2024--TFTEC-Cloud/issues/14) - Acompanhar se o [[DNS]] do seu domínio já mudou para o do Azure<br>
[Whats My DNS](https://github.com/Wanderson304/Base-de-conhecimento-Olimpi-adas-Azure-2024--TFTEC-Cloud/issues/15) - Verificar se o seu DNS no Azure está propagando [[Não será um problema se não estiver 100% propagando<br>
[Ferramenta - MRemote](https://github.com/Wanderson304/Base-de-conhecimento-Olimpi-adas-Azure-2024--TFTEC-Cloud/issues/11) - Acesso remoto <br>

**Comandos e Scripst**

**1 - Comando para forçar a replicação do Entra Connect:**

Abra o PowerShell em modo adm e execute o mando abaixo: <br>

_Start-ADSyncSyncCycle -PolicyType Delta_

**2 - Comando para testar a migração do DNS:**

Abra o cmd em modo adm, substitua a palavra seudomini, pelo nome do seu dominio, aperte enter. <br>
O resutado esperado é que retorne o ns do azure. Ex: [[ns2-07.azure-dns.net]] <br>

_nslookup -type=SOA seudominio_






