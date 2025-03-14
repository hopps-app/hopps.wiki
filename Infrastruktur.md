# Standard-Setup unserer Server

Hopps unterhält Server (VMs) bei Hetzner. Dort läuft ein Portainer, welches die Container mit Docker Compose managt. Jeder Server ist grundausgestattet mit

* einem off the shelf Ubuntu
* [zellij](https://zellij.dev/), alternativ [tmux](https://github.com/tmux/tmux/wiki)
* einer angepassten `.vimrc` für vim
* [oh-my-zsh](https://ohmyz.sh/) mit zsh als Standard-Shell und einigen aktivierten Plugins

## Anmelden mit SSH

Zuerst muss ein Schlüsselpaar erzeugt werden

    cd .ssh
    ssh-keygen -f hopps


In .ssh liegen nun die beiden Dateien `hopps` und `hopps.pub`. Der Inhalt von `hopps.pub` muss nun an @d135_1r43 geschickt werden, um in die 
`./authorized_keys` von dem Benutzer `root` eingetragen werden zu können. 

Um sich besonders leicht einloggen zu können, macht es Sinn folgenden Block in die .ssh/config zu schreiben:

    Host hopps.app
    Hostname hopps.app
    User root
    IdentityFile ~/.ssh/hopps

Jetzt kann man sich mit `ssh hopps.app` ohne Passwort einloggen. 

# Übersicht über unsere Server

## hopps-4gb-nbg1-01

* 128.140.15.118
* 2a01:4f8:c2c:1724::/64
* hopps.app

Login nur via SSH Keys. @d135_1r43 vergibt den Zugang. 

## Docker
Es ist die `docker engine` mit dem `docker compose` Plugin installiert.  
Diese sind mittels  dem Paket-Manager `apt` nach der [offiziellen Dokumentation](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository) installiert.

### Portainer
Portainer wird zum Management der Docker Container verwendet.  
Derzeit ist Portainer unter [https://128.140.14.118:9443](https://128.140.14.118:9443) abrufbar. Hier ist es möglich sich mit dem GitHub Account anzumelden.

Ports: 
* `9443`
* `8000`

#### OAuth GitHub Credentials
* Erstelle eine Client ID und Client Secret nach [https://docs.github.com/en/enterprise-cloud@latest/apps/oauth-apps/building-oauth-apps/creating-an-oauth-app](https://docs.github.com/en/enterprise-cloud@latest/apps/oauth-apps/building-oauth-apps/creating-an-oauth-app)
* Nutze die ID und das Secret für Portainer

#### Custom OAuth
Da die Build-In OAuth Konfiguration für GitHub ein Business Feature ist wurden die Information [manuell hinzugefügt](https://docs.portainer.io/admin/settings/authentication/oauth#custom): 
* Client ID: `GitHub OAuth Application`
* Client Secret: `GitHub OAuth Application`
* Authorization URL: `https://github.com/login/oauth/authorize`
* Access token URL: `https://github.com/login/oauth/access_token`
* Resource URL: `https://api.github.com/user`
* Redirect URL: `https://128.140.15.118:9443`
* Logout URL: `https://github.com/logout`
* User Identifier: `name`
* Scopes: `id,email,name`

Die URLs hierfür wurden der [GitHub Dokumentation](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps) entnommen 

### MinIO
MinIO ist unter folgender IP zu erreichen:
[http://128.140.15.118:9001/](http://128.140.15.118:9001/)

### NGINX Proxy Manager
* wird als Reverse Proxy Management genutzt
Erreichbar unter:
[http://128.140.15.118:81/](http://128.140.15.118:81/)

## DevOps Setup
In unserer Kubernetes Umgebung verwenden wir [FluxCD](https://fluxcd.io/) für das automatische Rollout (GitOps).
Für das lokale Setup werden folgende Tools benötigt:
- [sops](https://github.com/getsops/sops)
- [age](https://github.com/FiloSottile/age)

Der private Key für die Entschlüsselung von bestehenden Secrets kann in unserem Password-Safe gefunden werden.

Die Kubernetes Manifeste können unter folgendem Pfad gefunden werden: https://github.com/hopps-app/hopps/tree/main/kubernetes/hopps

### Neue Secrets hinzufügen
1. Lege eine .env mit dem folgenden Namensschema an "*-decrypted.env" an

2. Verschlüsseln der .env Datei
```BASH
sops -e *-decrypted.env > *-encrypted.env
```

3. Secret in kustomization.yaml aufnehmen
```YAML
# ...
secretGenerator:
  # neues Secret
  - name: <secret-name>
    envs:
      - secrets/*-encrypted.env
```

### Bestehendes Secret bearbeiten
1. Private Key aus vaultwarden herunterladen
2. Secret ablegen
  - Windows: `%AppData%\sops\age\keys.txt`
  - Linux: `$HOME/.config/sops/age/keys.txt`
  - macOS: `$HOME/Library/Application Support/sops/age/keys.txt`
3. Secret updaten
  - a. Secret mit Texteditor bearbeiten `sops *-encrypted.env`
  - b. Secret decrypten `sops -d *-encrypted.env > *-decrypted.env` und bearbeiten und dann neu verschlüsseln `sops -e *-decrypted.env > *-encrypted.env`

## Connect Local Lens with Flux Multicluster
1. Install [Lens](https://k8slens.dev/download). (It also installs [kubectl](https://kubernetes.io/de/docs/tasks/tools/install-kubectl/) if not installed, yet)
2. Create an Account in Lens, if not already existing. You may also use your Github Account.
3. Copy the complete Notes section from the [Vaultwarden Kubernetes Cluster Config](https://vault.hopps.cloud/#/vault?organizationId=77bc3073-7372-488e-995c-2cd208f6cbb0&itemId=22fd4a66-8e95-49f3-bd21-b0d7b023351f) to your local user directory `~/.kube/config`. The name of the file is not important, but the standard would be something with `config`
4. After this, you might need to close Lens. On windows, ensure to really close the process via TaskManager or by clicking on the Lens Icon in your tasklist with right click and hit the 'Close' Button.
5. Now you should see a new Cluster in Your Local Kubeconfigs in Lens. But, it is still red, because you need to configure the Namespace.

![image](https://github.com/user-attachments/assets/0918401a-1445-4cbe-822f-68979271842d)

6. Right click on the Cluster Name. In this case "default" and then click "Show cluster Settings".
7. Navigate to "Namespaces" and enter `hopps-dev`. Hit Enter. Now right click on the Cluster and hit "Disconnect" and then "Connect" again, to refresh the Namespace Settings. Now you should be able to see everything.

![image](https://github.com/user-attachments/assets/f5362e87-6911-4fce-a783-0cb2a068d73c)








