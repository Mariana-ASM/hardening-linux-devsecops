# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Box oficial do Ubuntu Server 22.04 LTS exigida na atividade
  config.vm.box = "ubuntu/jammy64"

  # Nome do host dentro do servidor Linux
  config.vm.hostname = "ubuntu-hardening"

  # Interface de rede privada (Host-Only) para acesso SSH direto e testes a partir do Windows
  config.vm.network "private_network", ip: "192.168.56.10"

  # Configurações da máquina virtual no VirtualBox
  config.vm.provider "virtualbox" do |vb|
    vb.name = "ubuntu-hardening-lab"
    vb.memory = "2048"
    vb.cpus = 2
  end
end
