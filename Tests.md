## Testing tchap desktop specificities

- [ ] Download and upload a file
- [ ] Receive a notification
- [ ] Start and receive a voice call
- [ ] Start and receive a video call
- [ ] Search a message in an encrypted room
- [ ] Search a message in a public room
- [ ] Reinitilizing the search should start the indexation again
- [ ] Links received in a tchap are opening the default browser
- [ ] Login using proconnect
- [ ] Start create an account flow
- [ ] Start forgot password flow
- [ ] Close existing session and reopen. It should load the existing session
- [ ] Close existing session and reopen. It should load the existing indexed messages and rooms
- [ ] Log out. It should clear all session and indexed data. Try to reopen the app, it should be tchap welcome page
- [ ] Offline tests


## Testing base features of tchap Web (Optional)
Two scopes must be tested in priority
- core features of Tchap
- testing new features, code impacted

- [x] créer un nouveau compte agent A
- [x] A. login avec un email
- [x] A. activer la sauvegarde automatique (il faut envoyer un premier message pour déclencher le dialog
  - [x] vérifier le vocabulaire utilisé : "Sauvegarde automatique des messages", "code de récupération" (pas de mention de la passphrase)
- [x] A. inviter un interne dans un salon, vérifier qu'il peut rejoindre le salon
  - [x] inviter en cherchant par nom, prenom
  - [x] inviter par email 
- [x] A. essayer d'inviter un externe dans un salon sans externe, ca doit être impossible
- [x] A. creer une room disponible pour les externe, inviter un externe E
- [x] E. créer un nouveau compte externe suite à l'invitation
- [x] E. login avec email. Rejoindre le salon dans lequel on est invité.
- [x] E. envoyer un fichier à travers l'anti-virus
- [x] E. vérifier que les externes n'ont pas accès à :
  - [x] la création de salon
  - [x] la liste des forum
  - [x] l'annuaire (chercher qqn ne donne aucun résultat)
- [x] A. exporter les participants de la room
- [x] A. logout, faire la procédure "Oublié mon mot de passe"
  - [x] le code de récupération doit être demandé, ensuite les messages sont bien déchiffrés
- [x] A. expirer le compte, vérifier que les clients affichent un truc cohérent, et qu'on peut réactiver le compte (si l'expiration est active)~
- [x] A. supprime son compte

En remplacement des cypress tests s'ils ne marchent pas : 
 - dans le message composer, on ne peut pas partager sa position
 - dans les settings, on ne voit pas "Expérimental/Labs"
 - in a public room
   - green icon in sidebar, header, room info
   - you cannot enable encryption
   - you cannot invite externs
 - in a private room
   - red icon in sidebar, header, room info
   - you cannot disable encryption
   - you can switch to allow-externs
 - in a private room with externs
   - orange icon in sidebar, header, room info
   - you cannot disable encryption
   - you cannot disallow externs
   - room header displays "ouvert aux externes"
