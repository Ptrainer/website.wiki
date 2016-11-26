Pour pouvoir lancer le serveur sur un Mac OS :
```bash
\curl -sSL https://get.rvm.io | bash -s stable
brew install postgres95
rvm get head
rvm reload
rvm install 2.3.0
rvm use 2.3.0@rails5.0 --create
rvm use 2.3.0@rails5.0 --default
gem install rails -v 5.0.0
```