Script for Software installation 
Softwares are : Java 17,8,21,Maven,NVM,IntelliJ IDEA, LIbreoffice, Notepad ++ ,Git,Postgresql DB Server,Mongo DB Server,PgAdmin,MOngo Compass, Redis, Filezilla,VS Code,POstman,7Zip,Brave Browser, Draw.io,Microsoft Edge,Chrome




#!/bin/bash

set -e

echo "🔄 Updating system..."
sudo apt update && sudo apt upgrade -y

echo "📦 Installing core packages (APT)..."
sudo apt install -y \
  openjdk-8-jdk \
  openjdk-17-jdk \
  openjdk-21-jdk \
  maven \
  git \
  filezilla \
  notepadqq \
  libreoffice \
  redis-server \
  postgresql \
  p7zip-full \
  curl \
  wget \
  software-properties-common \
  apt-transport-https \
  ca-certificates \
  gnupg \
  lsb-release \
  snapd

echo "🧼 Cleaning APT cache..."
sudo apt autoremove -y
sudo apt clean

echo "📥 Installing Snap packages (in parallel)..."
snap install code --classic &
snap install postman &
snap install intellij-idea-community --classic &
snap install drawio &
snap install brave &
wait

echo "📥 Installing NVM (Node Version Manager)..."
export NVM_DIR="$HOME/.nvm"
if [ ! -d "$NVM_DIR" ]; then
  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
  source "$NVM_DIR/nvm.sh"
  nvm install --lts
else
  echo "NVM already installed."
fi

echo "📥 Installing Google Chrome..."
wget -q https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome-stable_current_amd64.deb || sudo apt -f install -y
rm -f google-chrome-stable_current_amd64.deb

echo "📥 Installing Microsoft Edge..."
wget -q https://packages.microsoft.com/repos/edge/pool/main/m/microsoft-edge-stable/microsoft-edge-stable_124.0.2478.80-1_amd64.deb
sudo apt install -y ./microsoft-edge-stable_*.deb || sudo apt -f install -y
rm -f microsoft-edge-stable_*.deb

echo "📥 Installing MongoDB..."
wget -qO - https://pgp.mongodb.com/server-6.0.asc | sudo gpg --dearmor -o /usr/share/keyrings/mongodb-server-6.0.gpg
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-6.0.gpg ] https://repo.mongodb.org/apt/ubuntu $(lsb_release -cs)/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list
sudo apt update
sudo apt install -y mongodb-org

echo "📥 Installing MongoDB Compass..."
wget -q https://downloads.mongodb.com/compass/mongodb-compass_1.42.1_amd64.deb
sudo apt install -y ./mongodb-compass_*.deb || sudo apt -f install -y
rm -f mongodb-compass_*.deb

echo "📥 Installing PgAdmin..."
curl https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/pgadmin.gpg
sudo sh -c 'echo "deb https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list'
sudo apt update
sudo apt install -y pgadmin4-desktop

echo "✅ All requested software has been installed!"
