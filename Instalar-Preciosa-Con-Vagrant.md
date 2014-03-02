Vagrant es una herramienta pensada para crear y manipular maquinas virtuales de manera sencilla y bastante automatizada, vamos a aprovechar esta posibilidad para armar un entorno de desarrollo simple para preciosa. Esta solución esta probada para funcionar solo desde la versión 13.04 de Ubuntu.

Primero que nada hace falta instalar Vagrant y VirtualBox.

    sudo apt-get install vagrant virtualbox

Luego hacer una carpeta para la maquina de Vagrant:

    mkdir preciosavag
    cd preciosavag

adentro de esa carpeta iniciamos una maquina virtual de Vagrant, esto implica bajar una imagen de aproximadamente 300MB, lo que va a tomar un poco de tiempo, pero con un solo comando:

    vagrant init saucy32 http://cloud-images.ubuntu.com/vagrant/saucy/current/saucy-server-cloudimg-i386-vagrant-disk1.box

Esto crea automáticamente un archivo de configuración Vagrantfile, lo abrimos, borramos todo lo que tiene adentro y ponemos estas lineas:

    # -*- mode: ruby -*-
    # vi: set ft=ruby :

    Vagrant.configure("2") do |config|
      config.vm.box = "saucy32"
      config.vm.box_url = "http://cloud-images.ubuntu.com/vagrant/saucy/current/saucy-server-cloudimg-i386-vagrant-disk1.box"
      config.vm.network :forwarded_port, guest: 8000, host: 8000
      config.vm.provision "shell", inline: "curl -o preciosasetup.sh https://gist.githubusercontent.com/matuu/9307326/raw/784918b07153ea3728eeedd656b2fb0eb72c9122/preciosasetup.sh; sh preciosasetup.sh #{ENV['REPO']}"
    end

En la consola exportar el link a tu fork del repositorio de preciosa, es importante que el link sea https, y no ssh para no tener problemas con las keys

    export REPO="<Link al repo en HTTPS>"

ahora levantamos la maquina virtual creada por Vagrant

    vagrant up

El proceso de instalación va a tomar un tiempo, porque implica instalar muchas cosas.

Por ultimo, luego de que termina el proceso de instalación, nos conectamos a la maquina virtual por ssh

    vagrant ssh

en el home, adentro de la carpeta preciosa tenemos la instalación de preciosa lista para usar!(Aun hace falta hacer syncdb)
