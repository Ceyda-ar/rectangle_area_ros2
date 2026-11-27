<img width="1339" height="891" alt="Başlıksız" src="https://github.com/user-attachments/assets/7eb43acf-29b4-4adc-b86e-e7f9995f94fc" /># RectangleArea Servisi (`alan_interfaces` & `alan_py`)

Bu proje, ROS 2 Humble ortamında özel bir servis arayüzü (`RectangleArea.srv`) kullanarak dikdörtgen alanı hesaplayan sunucu (`server`) ve istemci (`client`) düğümlerini içerir. Negatif veya sıfır değerler `bool success` bayrağı ile reddedilmektedir.

## Paket Yapısı
- **`alan_interfaces`:** `RectangleArea.srv` servis tanımını içerir (`width`, `height` -> `area`, `success`).
- **`alan_py`:** Servis sunucusu (`server.py`) ve komut satırından parametre alan istemci (`client.py`) düğümlerini içerir.

## Kurulum ve Derleme

```bash
cd ~/ros2_ws
colcon build --packages-select alan_interfaces alan_py
source install/setup.bash
```

## Çalıştırma Komutları

1. **Sunucu Düğümünü Başlatma:**
   ```bash
   ros2 run alan_py server
   ```

2. **İstemci Düğümü ile Test Etme:**
   ```bash
   # Geçerli değerler
   ros2 run alan_py client 5.0 4.0

   # Negatif değer kontrolü (Bonus)
   ros2 run alan_py client -3.0 4.0
   ```

3. **Terminalden Doğrudan Servis Çağrısı (`ros2 service call`):**
   ```bash
   ros2 service call /rectangle_area alan_interfaces/srv/RectangleArea "{width: 6.5, height: 2.0}"
   ros2 service call /rectangle_area alan_interfaces/srv/RectangleArea "{width: -2.0, height: 5.0}"
   ```

## Doğrulama Çıktısı

```text
$ ros2 service call /rectangle_area alan_interfaces/srv/RectangleArea "{width: 6.5, height: 2.0}"
requester: making request: alan_interfaces.srv.RectangleArea_Request(width=6.5, height=2.0)

response:
alan_interfaces.srv.RectangleArea_Response(area=13.0, success=True)

$ ros2 service call /rectangle_area alan_interfaces/srv/RectangleArea "{width: -2.0, height: 5.0}"
requester: making request: alan_interfaces.srv.RectangleArea_Request(width=-2.0, height=5.0)

response:
alan_interfaces.srv.RectangleArea_Response(area=0.0, success=False)
```

## Terminal Ekran Görüntüsü

