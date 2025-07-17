
## DevOps Setup
In unserer Kubernetes Umgebung verwenden wir [FluxCD](https://fluxcd.io/) für das automatische Rollout (GitOps).
Für das lokale Setup werden folgende Tools benötigt:
- [sops](https://github.com/getsops/sops)
- [age](https://github.com/FiloSottile/age)

Der private Key für die Entschlüsselung von bestehenden Secrets kann in unserem [Password-Safe](https://vault.hopps.cloud/#/vault?organizationId=77bc3073-7372-488e-995c-2cd208f6cbb0&itemId=b9190454-220a-4a4c-b6ff-5bbf9a4a1692) gefunden werden.

Put the content in a file called keys.txt:
- Mac: /Users/`**YOUR USERNAME**`/Library/Application\ Support/sops/age/keys.txt
- Windows: ? somewhere in appdata ? 
- Linux: ?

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
3. Copy the complete Notes section from the [Vaultwarden Kubernetes Cluster Config](https://vault.hopps.cloud/#/vault?organizationId=77bc3073-7372-488e-995c-2cd208f6cbb0&itemId=22fd4a66-8e95-49f3-bd21-b0d7b023351f) to your local user directory `~/.kube/`. The name of the file is not important, but the standard would be something with `config`
4. After this, you might need to close Lens. On windows, ensure to really close the process via TaskManager or by clicking on the Lens Icon in your tasklist with right click and hit the 'Close' Button.
5. Now you should see a new Cluster in Your Local Kubeconfigs in Lens. But, it is still red, because you need to configure the Namespace.

![image](https://github.com/user-attachments/assets/0918401a-1445-4cbe-822f-68979271842d)

6. Right click on the Cluster Name. In this case "default" and then click "Show cluster Settings".
7. Navigate to "Namespaces" and enter `hopps-dev`. Hit Enter. Add two more namespaces: `hopps-demo`, `hopps-prod` Now right click on the Cluster and hit "Disconnect" and then "Connect" again, to refresh the Namespace Settings. Now you should be able to see everything.

![image](https://github.com/user-attachments/assets/f5362e87-6911-4fce-a783-0cb2a068d73c)








