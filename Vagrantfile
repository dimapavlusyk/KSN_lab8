
Vagrant.configure("2") do |config|
  # Варіант 19 — Rocky Linux 9
  config.vm.box = "generic/rocky9"

  # Назва віртуальної машини
  config.vm.hostname = "lab8-rocky9"

  # Порт 8080 на хості -> порт 80 у VM
  config.vm.network "forwarded_port",
    guest: 80, host: 8080, host_ip: "127.0.0.1"

  # Спільна папка
  config.vm.synced_folder ".", "/vagrant"

  # Ресурси віртуальної машини
  config.vm.provider "virtualbox" do |vb|
    vb.name = "lab8-rocky9"
    vb.memory = 1024
    vb.cpus = 1
  end

  # Автоматичне встановлення Nginx
  config.vm.provision "shell", inline: <<-SHELL
    dnf install -y nginx
    systemctl enable --now nginx
    if systemctl is-active --quiet firewalld; then
      firewall-cmd --permanent --add-service=http
      firewall-cmd --reload
    fi
  SHELL
end
