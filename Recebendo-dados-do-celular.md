Para utilizar os nós que recebem dados do celular, primeiro é preciso prepará-lo para enviar os dados.

* Instale o aplicativo [IP Webcam](https://play.google.com/store/apps/details?id=com.pas.webcam&hl=pt_BR) da Play Store
* Abra o aplicativo, e vá para o menu de configurações "Data logging"
    * Selecione "Enable data logging"
    * Defina "Sensor data retention" para 5 s. Tempos maiores podem levar a perda de desempenho do nó.
    * Dentre os sensores, selecione apenas "Accelerometer", "Magnetic field" e "Gyroscope"
* Altere "Video preferences" para as opções desejadas. Uma "quality" muito alta pode levar a um delay na imagem, porém uma muito baixa pode gerar imagens com qualidade muito baixa
* Se quiser manter a transmissão funcionando enquanto utiliza outros aplicativos, em "Optional permissions" selecione "Allow streaming in background"
* Inicie a transmissão em "Start server". Irá aparecer na parte inferior da imagem o endereço IP, como, por exemplo, "http://192.168.x.xx:8080". Anote apenas os números "192.168.x.xx"
   * É recomendável alterar o endereço IP do celular para um IP fixo, para evitar precisar pegar o endereço toda vez que for utilizar
   * Observe que, enquanto a transmissão estiver ocorrendo, você terá um uso de bateria mais elevado
* Inicie o nó desejado
* Altere o parâmetro "ip" do nó para o endereço que você anotou
   * Por exemplo, para alterar o ip do nó "/imu_receiver": `ros2 param set /imu_receiver ip numero_anotado`
   * Coloque o endereço sem o "http://" e sem a porta "8080"
* Agora, você já deve estar recebendo os dados do celular e publicando eles nos tópicos correspondentes!