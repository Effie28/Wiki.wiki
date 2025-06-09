1. Mount NAS on your computer:
```
sudo mount -t nfs 10.68.14.38:/volume1/FoMo /mnt/bigfoot
```
2. Install [fomo_sdk](https://github.com/norlab-ulaval/fomo-sdk):
```
git clone git@github.com:norlab-ulaval/fomo-sdk.git
```
3. Download GNSS rosbag and open it in Foxglove using the layout `GNSS View` to look for high GNSS uncertainty and identify the trajectory within that Deployment day to download (for step 4):
```
cp /mnt/bigfoot/Deployment_2_21nov2024/gnss/mcap_emlid_rosbag/ /media/effie/Effie_SSD/FoMo/Deployment_2_21nov2024/mcap_emlid_rosbag/
```
![image](https://github.com/user-attachments/assets/127e8b51-1f74-4958-abb8-323bc90c93c8)

4. Export FoMo trajectory from Deployment day:
```
python3 ~/repos/fomo-sdk/fomo_sdk/export_subbag.py -i /mnt/bigfoot/Deployment_2_21nov2024/mcap_magenta -o /media/effie/Effie_SSD/FoMo/Deployment_2_21nov2024/mcap_magenta -c ~/repos/fomo-sdk/config/GT_export/effie.yaml
```
