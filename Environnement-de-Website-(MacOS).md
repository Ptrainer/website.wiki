## Environnement
```bash
\curl -sSL https://get.rvm.io | bash -s stable
brew install postgres95
rvm get head
rvm reload
rvm install 2.3.0
rvm use 2.3.0@rails5.0 --create
rvm use 2.3.0@rails5.0 --default
gem install rails -v 5.0.0
gem install bundler
```
## Lancer le serveur
```
rvm use 2.3.0@rails5.0
bundle install #la première fois
rake db:create #la première fois
bundle update #si mise à jour nécéssaire
rake db:migrate #si mise à jour nécéssaire
rails s
```
##Problèmes
- Possibilité d'avoir du mal a installer la gem nokogiri (http://stackoverflow.com/questions/40038953/installing-nokogiri-on-mac-os-sierra-10-12)

##Ajouts
- Pour faire fonctionner la génération de l'erd `brew install graphviz`