Kafka,JMeter,Snowflake,STS


#!/bin/bash

set -e  # Exit immediately on error
set -u  # Treat unset variables as errors

# === Variables ===

# URLs for tar.gz or zip downloads
STS_URL="https://download.springsource.com/release/STS4/4.22.0.RELEASE/dist/e4.27/spring-tool-suite-4-4.22.0.RELEASE-e4.27.0-linux.gtk.x86_64.tar.gz"
JMETER_URL="https://archive.apache.org/dist/jmeter/binaries/apache-jmeter-5.6.2.tgz"
KAFKA_URL="https://downloads.apache.org/kafka/3.6.1/kafka_2.13-3.6.1.tgz"

INSTALL_DIR="/opt"
LINK_DIR="/usr/local/bin"

# === Functions ===

install_snap_apps() {
  echo "📦 Installing GUI apps via snap..."
  sudo snap install code --classic
  sudo snap install postman
  sudo snap install chromium
}

install_deb_apps() {
  echo "📦 Installing .deb apps..."
  # Example: Install Google Chrome
  wget -q https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
  sudo apt install -y ./google-chrome-stable_current_amd64.deb
  rm google-chrome-stable_current_amd64.deb
}

install_tarball_app() {
  local url=$1
  local name=$2

  echo "📦 Installing $name from tarball..."

  filename=$(basename "$url")
  folder_name=${filename%%.*}  # crude, but works for now

  cd /tmp
  wget -q "$url"
  sudo tar -xzf "$filename" -C "$INSTALL_DIR"
  rm "$filename"

  extracted_dir=$(tar -tf "$filename" | head -1 | cut -f1 -d"/")

  if [ -d "$INSTALL_DIR/$extracted_dir/bin" ]; then
    sudo ln -sf "$INSTALL_DIR/$extracted_dir/bin/"* "$LINK_DIR/"
  fi
}

install_spring_tool_suite() {
  echo "📦 Installing Spring Tool Suite..."
  filename=$(basename "$STS_URL")
  cd /tmp
  wget -q "$STS_URL"
  sudo tar -xzf "$filename" -C "$INSTALL_DIR"
  extracted_dir=$(tar -tf "$filename" | head -1 | cut -f1 -d"/")
  sudo ln -sf "$INSTALL_DIR/$extracted_dir/STS" "$LINK_DIR/sts"
  rm "$filename"
}

install_snowflake() {
  echo "📦 Installing Snowflake CLI via bootstrap script..."
  curl -s https://raw.githubusercontent.com/snowflakedb/snowsql-bootstrap/master/install.sh | bash
}

skip_solar_putty() {
  echo "❌ Skipping Solar-PuTTY (Windows-only)"
}

# === Main ===

echo "🔧 Starting setup..."

install_snap_apps
install_deb_apps
install_tarball_app "$JMETER_URL" "JMeter"
install_tarball_app "$KAFKA_URL" "Kafka"
install_spring_tool_suite
skip_solar_putty
install_snowflake

echo "✅ All tools installed successfully!"
