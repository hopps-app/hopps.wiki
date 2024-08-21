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
