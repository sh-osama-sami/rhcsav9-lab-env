VAGRANTFILE_API_VERSION = "2"
VAGRANT_DISABLE_VBOXSYMLINKCREATE = "1"

RHEL9_BOX = ENV.fetch("RHEL9_BOX", "generic/rhel9")
DOMAIN = "lab.example.com"
NETWORK_PREFIX = "192.168.55"

HOSTS = {
  "repo" => {
    ip: "#{NETWORK_PREFIX}.149",
    hostname: "repo.#{DOMAIN}",
    memory: 2048,
    cpus: 1
  },
  "servera" => {
    ip: "#{NETWORK_PREFIX}.150",
    hostname: "servera.#{DOMAIN}",
    aliases: ["server1", "server1.#{DOMAIN}"],
    memory: 2048,
    cpus: 1,
    disks: [
      { name: "servera-data-1.vdi", size: 10 * 1024 }
    ]
  },
  "serverb" => {
    ip: "#{NETWORK_PREFIX}.151",
    hostname: "serverb.#{DOMAIN}",
    aliases: ["server2", "server2.#{DOMAIN}"],
    memory: 2048,
    cpus: 1,
    disks: [
      { name: "serverb-data-1.vdi", size: 10 * 1024 },
      { name: "serverb-data-2.vdi", size: 10 * 1024 }
    ],
    extra_ips: ["#{NETWORK_PREFIX}.175", "#{NETWORK_PREFIX}.176"]
  },
  "workstation" => {
    ip: "#{NETWORK_PREFIX}.152",
    hostname: "workstation.#{DOMAIN}",
    memory: 4096,
    cpus: 2,
    gui: true
  }
}

HOSTS_BLOCK = HOSTS.flat_map do |name, host|
  aliases = [host[:hostname], name, *Array(host[:aliases])].uniq
  "#{host[:ip]} #{aliases.join(" ")}"
end.join("\n")

BASELINE_PROVISION = <<-SHELL
set -e
hostnamectl set-hostname __HOSTNAME__
cat >/etc/hosts <<'EOF'
127.0.0.1 localhost localhost.localdomain localhost4 localhost4.localdomain4
::1 localhost localhost.localdomain localhost6 localhost6.localdomain6
__HOSTS_BLOCK__
EOF
SHELL

ROCKY_BOOTSTRAP_REPOS = <<-SHELL
cat >/etc/yum.repos.d/lab-bootstrap-rocky.repo <<'EOF'
[lab-bootstrap-baseos]
name=Lab Bootstrap Rocky 9 BaseOS
baseurl=https://download.rockylinux.org/pub/rocky/9/BaseOS/x86_64/os/
enabled=1
gpgcheck=0

[lab-bootstrap-appstream]
name=Lab Bootstrap Rocky 9 AppStream
baseurl=https://download.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/
enabled=1
gpgcheck=0

[lab-bootstrap-crb]
name=Lab Bootstrap Rocky 9 CRB
baseurl=https://download.rockylinux.org/pub/rocky/9/CRB/x86_64/os/
enabled=1
gpgcheck=0
EOF
SHELL

REPO_PROVISION = <<-SHELL
set -e
#{ROCKY_BOOTSTRAP_REPOS}
if command -v dnf >/dev/null 2>&1; then
  dnf -y install httpd mod_ssl
fi
mkdir -p /var/www/html/BaseOS /var/www/html/AppStream
cat >/etc/httpd/conf.d/lab-repo-proxy.conf <<'EOF'
SSLProxyEngine On
ProxyRequests Off
ProxyPreserveHost Off

ProxyPass /BaseOS/ https://download.rockylinux.org/pub/rocky/9/BaseOS/x86_64/os/
ProxyPassReverse /BaseOS/ https://download.rockylinux.org/pub/rocky/9/BaseOS/x86_64/os/

ProxyPass /AppStream/ https://download.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/
ProxyPassReverse /AppStream/ https://download.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/
EOF
restorecon -Rv /var/www/html >/dev/null 2>&1 || true
setsebool -P httpd_can_network_connect on >/dev/null 2>&1 || true
systemctl enable --now httpd
if systemctl is-active --quiet firewalld; then
  firewall-cmd --permanent --add-service=http >/dev/null 2>&1 || true
  firewall-cmd --reload >/dev/null 2>&1 || true
fi
SHELL

WORKSTATION_PROVISION = <<-SHELL
set -e
#{ROCKY_BOOTSTRAP_REPOS}
if command -v dnf >/dev/null 2>&1; then
  dnf -y group install "Server with GUI"
  dnf -y install gnome-terminal
  systemctl set-default graphical.target
fi
if command -v grubby >/dev/null 2>&1; then
  grubby --update-kernel=ALL --remove-args="nomodeset text"
fi
if [ -f /etc/default/grub ]; then
  sed -i -e 's/\\bnomodeset\\b//g' -e 's/\\btext\\b//g' /etc/default/grub
fi
SHELL

Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  config.vm.box = RHEL9_BOX
  config.vm.box_check_update = false
  config.ssh.insert_key = false

  HOSTS.each do |name, host|
    config.vm.define name do |node|
      node.vm.box = ENV.fetch("#{name.upcase}_BOX", RHEL9_BOX)
      node.vm.hostname = host[:hostname]
      node.vm.network "private_network", ip: host[:ip]

      Array(host[:extra_ips]).each do |ip|
        node.vm.network "private_network", ip: ip
      end

      node.vm.synced_folder ".", "/vagrant",
        type: "rsync",
        rsync__exclude: [".git/", ".vagrant/", "*.vdi"]

      node.vm.provider "virtualbox" do |vb|
        vb.name = "rhcsa9-#{name}"
        vb.memory = host[:memory].to_s
        vb.cpus = host[:cpus]
        if host[:gui]
          vb.gui = true
          vb.customize ["modifyvm", :id, "--graphicscontroller", "vmsvga"]
        end

        Array(host[:disks]).each_with_index do |disk, index|
          disk_path = File.join(__dir__, disk[:name])
          unless File.exist?(disk_path)
            vb.customize ["createhd", "--filename", disk_path, "--variant", "Standard", "--size", disk[:size]]
          end
          vb.customize ["storageattach", :id,
            "--storagectl", "SATA Controller",
            "--port", index + 1,
            "--device", 0,
            "--type", "hdd",
            "--medium", disk_path]
        end
      end

      node.vm.provision "shell",
        inline: BASELINE_PROVISION
          .gsub("__HOSTNAME__", host[:hostname])
          .gsub("__HOSTS_BLOCK__", HOSTS_BLOCK)

      if name == "repo"
        node.vm.provision "shell", inline: REPO_PROVISION
      elsif name == "workstation"
        node.vm.provision "shell", inline: WORKSTATION_PROVISION
      end
    end
  end
end
