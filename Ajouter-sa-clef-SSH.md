# Générer la clef SSH

Dans un premier temps, vérifier que vous n'avez pas dejà généré une clef SSH en lancant la commande suivante dans un terminal \: <br>
`$ ls ~/.ssh/*.pub` <br><br>
Si vous avez un résultat, allez à la partie **Ajouter sa clef SSH sur github**, sinon générez une clef en entrant cette commande dans le terminal en remplacant `"your_email@mail.com"` par l'adresse email que vous utilisez sur git. \: <br>
`$ ssh-keygen -t rsa -b 4096 -C "your_email@mail.com"` <br><br>
`$ Enter file in which to save the key (/home/etudiant/.ssh/id_rsa):` <br>
Appuyez sur la touche "Entrée". <br><br>
`$ Enter passphrase (empty for no passphrase):` <br>
Appuyez sur la touche "Entrée". <br><br>
`$ Enter same passphrase again:` <br>
Appuyez sur la touche "Entrée". <br><br>
Désormais, vos clefs SSH (privée et publique) se trouve à cette adresse \:
`~/.ssh/` <br>
**id_rsa** est votre clef privée et **id_rsa.pub** est votre clef publique (celle que vous partagez).<br><br>
Maintenant, il faut ajouter votre clef publique sur github.
 

# Ajouter sa clef SSH sur github
Affichez votre clef publique avec la commande et copiez tout le résultat de cette commande \: <br>
$ cat ~/.ssh/id_rsa.pub <br><br>

Maintenant,  connectez-vous sur github \: <br>
1. Cliquez sur votre avatar en haut à droite de la page<br>
2. Cliquez sur **settings**
3. Cliquez sur **SSH and GPG keys** dans le menu à gauche de la page
4. Dans la partie SSH keys cliquez sur le bouton **New SSH key**
5. Dans le bloc **Key**, collez votre clef publique (et, si vous le souhaitez, ajoutez un titre à votre clef dans le bloc **Title**)
6. Cliquez sur **Add SSH key** pour ajouter votre clef

Voilà, désormais votre clef SSH est ajoutée sur github.




