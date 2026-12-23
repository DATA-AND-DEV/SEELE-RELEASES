# SEELE — versões

**Voz, vídeo e texto auto-hospedados. O servidor é seu.**

Você sobe um servidor na sua máquina. Seus amigos conectam nele, e quem hospeda
decide quem entra. Dá para usar sem criar conta. A conta é opcional, e um serviço
nosso só ajuda os computadores a se acharem.

**Este repositório guarda os pacotes, e só eles.** Não há código aqui. Ele existe
para que os arquivos que o SEELE baixa — e que você baixa — fiquem públicos,
mesmo quando o código não estiver. Isso é seguro por construção: cada pacote é
assinado, e a chave que confere a assinatura mora dentro do app. **Quem hospeda
os arquivos não precisa ser confiável**; quem tem a chave, sim.

---

## Para quem é

**O SEELE é feito para adultos e grupos privados. Não é recomendado para menores
de 18 anos.**

- **Só entra quem é chamado.** Não existe lista, busca nem recomendação de
  servidores: a pessoa precisa do convite, do nome ou do endereço.
- **Quem hospeda manda no servidor dele:** aprova quem entra, dá e tira
  permissões, apaga mensagens, expulsa e bane. Nós não vemos o que se conversa
  ali e não conseguimos apagar nada de lá.
- **É proibido** usar o SEELE para explorar, aliciar ou expor crianças e
  adolescentes, ameaçar pessoas ou cometer qualquer crime.
- **Viu alguém em perigo?** Ligue 190. Violência contra criança ou adolescente:
  Disque 100.

---

## O que baixar

Vá em **[Releases](../../releases/latest)** e pegue **um** arquivo:

| sistema | arquivo |
|---|---|
| **Windows** | `SEELE_<versão>_x64-setup.exe` |
| **macOS** | `SEELE_<versão>_<arquitetura>.dmg` |
| **Linux** | o `.deb` — Debian, Ubuntu e derivados |

Dentro de cada um vão as duas metades do SEELE: **`SEELE`**, o cliente gráfico,
que tem um botão **HOSPEDAR AQUI** e com o qual você nunca precisa abrir um
terminal; e **`seeled`**, o servidor, para quem quer um Server no ar o tempo
todo — só uma das máquinas precisa dele.

O `seeled` viaja dentro do pacote: no macOS ele fica em
`/Applications/SEELE.app/Contents/MacOS/seeled`, no Linux o `.deb` o põe no
`PATH`, e no Windows ele fica na pasta do programa.

### O `.dmg` traz a arquitetura no nome, e o motivo importa

`aarch64` é Apple Silicon; `x86_64` é Intel. **Se a arquitetura do seu Mac não
estiver na página, aquela versão não foi construída para ele** — e o SEELE
instalado num Mac da outra arquitetura não recebe essa atualização.

Não é descuido: os pacotes saem da máquina de quem publica, e uma máquina tem uma
arquitetura. Está escrito aqui porque um download que não existe é indistinguível
de um download que sumiu.

### Os outros arquivos não são para instalar

- **`SHA256SUMS`** — as somas de tudo o que está na página. Responde *«o arquivo
  chegou inteiro»*.
- **`.sig`** — a assinatura de cada pacote. Responde *«veio de quem tem a chave do
  projeto»*, e é ela que o próprio SEELE confere antes de instalar uma
  atualização.
- **`latest.json`** — o índice que o botão de atualizar procura.
- **`.app.tar.gz`** — o que o SEELE do macOS baixa quando se atualiza sozinho.
  Para instalar da primeira vez, o arquivo é o `.dmg`.
- **`seele-cli-<versão>-<sistema>`** — só o `seeled`, sem o cliente gráfico, para
  quem vai deixar um servidor no ar e não quer o resto.

---

## Conferir o que você baixou

Compare com a linha correspondente do `SHA256SUMS`:

```sh
# macOS
shasum -a 256 SEELE_0.10.0_aarch64.dmg

# Linux
sha256sum SEELE_0.10.0_amd64.deb
```

```powershell
# Windows
Get-FileHash SEELE_0.10.0_x64-setup.exe -Algorithm SHA256
```

**Uma pergunta que estes pacotes não respondem:** *«veio daquele código»*. Eles
são construídos nas máquinas de quem publica, e não numa integração contínua, o
que significa que **não há atestado de procedência do GitHub**. `gh attestation
verify` vai dizer que não encontrou atestado para estes arquivos — isso é o
esperado aqui, e não sinal de adulteração.

---

## Na primeira vez que abrir

**Nada aqui é assinado com certificado de sistema operacional.** Certificado de
assinatura de código é caro e anual; a assinatura que este projeto tem é a que
protege as atualizações, que é a que importa para quem já instalou.

**No macOS** o sistema dirá que *não consegue verificar se o app contém
malware*, e o botão que ele oferece é «Mover para o Lixo». Não é detecção de
nada — é a ausência de notarização. A saída:

```sh
xattr -dr com.apple.quarantine /Applications/SEELE.app
```

Ou, sem terminal: botão direito no app → **Abrir**.

**No Windows** o SmartScreen avisa. O caminho é **Mais informações** →
**Executar assim mesmo**.

---

## As atualizações vêm sozinhas

O SEELE instalado procura a versão nova por conta própria e confere a assinatura
antes de aplicá-la. Você não precisa voltar aqui.

**Durante a migração, cada versão sai em duas casas:**
`DATA-AND-DEV/SEELE-RELEASES`, que é esta, e `DATA-AND-DEV/SEELE`, que era onde
as versões moravam antes. O endereço de atualização é gravado dentro do app no
dia em que ele foi instalado, então quem instalou o SEELE antes da mudança ainda
olha para a casa antiga — e a atualização que muda esse endereço tem de chegar
por ela. Enquanto isso durar, as duas recebem tudo.

Se você está instalando agora, isso não muda nada para você.

---

## Cinco minutos

Numa máquina, abra o SEELE e aperte **HOSPEDAR AQUI**. Ou, no terminal:

```sh
seeled 0.0.0.0:8383
```

Ele imprime o endereço para usar na outra máquina e a impressão digital do
certificado. Na outra, abra o SEELE e ponha o endereço.

Duas coisas que economizam meia hora:

- **A porta 8383 é UDP**, porque o transporte é QUIC. É o erro de firewall mais
  comum aqui, porque a regra que se escreve de cabeça é sempre TCP. No Windows o
  instalador cria a regra sozinho.
- **Fones dos dois lados.** Não há cancelamento de eco, e sem fones haverá
  realimentação.

---

## O que mudou em cada versão

Está no corpo de cada release, e só o que mudou naquela versão. A última seção
do corpo é sobre como aquele pacote em particular foi construído.
