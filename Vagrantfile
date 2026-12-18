Vagrant.configure("2") do |config|
  config.vm.box = "oraclelinux/9"
  config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/9.json"

  config.vm.define "nfs-server" do |server|
    server.vm.hostname = "nfs-server"
    server.vm.network "private_network", ip: "192.168.56.10"

    server.vm.provider "virtualbox" do |vb|
      vb.name = "fildelare-nfs-server"
      vb.memory = 1024
      vb.cpus = 1
    end
  end

  config.vm.define "nfs-client1" do |client1|
    client1.vm.hostname = "nfs-client1"
    client1.vm.network "private_network", ip: "192.168.56.11"

    client1.vm.provider "virtualbox" do |vb|
      vb.name = "fildelare-nfs-client1"
      vb.memory = 1024
      vb.cpus = 1
    end
  end

  config.vm.define "nfs-client2" do |client2|
    client2.vm.hostname = "nfs-client2"
    client2.vm.network "private_network", ip: "192.168.56.12"

    client2.vm.provider "virtualbox" do |vb|
      vb.name = "fildelare-nfs-client2"
      vb.memory = 1024
      vb.cpus = 1
    end
  end
end