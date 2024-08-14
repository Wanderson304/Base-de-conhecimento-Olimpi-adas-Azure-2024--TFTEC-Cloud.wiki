**Ferramentas**

**KeePass** - Para guardar senha dos seus ambientes

[Baixar KeePas](https://sourceforge.net/projects/keepass/files/KeePass%202.x/2.57/KeePass-2.57-Setup.exe/download) <br>
[Aprenda a usar o Keepass](https://www.youtube.com/watch?v=nJwqW6-8JLA&t=69s) <br>

**DNS Lookup** - Acompanhar migração de DNS <br>

[Clique aqui para verificar se seu dominio já foi migrado para o DNS do Azure](https://mxtoolbox.com/DnsLookup.aspx) <br>

**Whats My DNS** - Verificar se o seu DNS está propagando <br>
- Use após confirmar que seu DNS migrou para o Azure <br>

[Clique aqui para verificar a propagação do seu DNS](https://pt.whatsmydns.me) <br>

Se a propagação está sendo realizada pelo Azure, você deve ver as seguintes informações:

![image](https://github.com/user-attachments/assets/65850b77-4b49-435d-ba8d-c28bafc492d3)

Se está assim, parabéns! Seu dominio está pronto para uso.

**Comando para forçar a replicação do Entra Connect:**

_Start-ADSyncSyncCycle -PolicyType Delta_

Comando para testar a migração do DNS:

_nslookup -type=SOA seudominio_

Outras ferramentas <br>

[bitwarden](https://bitwarden.com/products/personal/) - Gestão de senhas - Vários recursos<br>

Ferramenta - MRemote - [Veja aqui](https://github.com/Wanderson304/Base-de-conhecimento-Olimpi-adas-Azure-2024--TFTEC-Cloud/issues/11) <br>


