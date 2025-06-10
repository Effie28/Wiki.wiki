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
# Deployment Overview


## FoMo runs

| Deployment Day | Date       | Weather                     | Red | Blue | Green | Magenta | Yellow | Orange | Emlid M2 Topic Name                                    | /emlid Topic in Rosbag | GNSS File Name      | Notes                                                         |
|:-------------------|:-----------------|:-----------------------------|:-----|:-----|:-----|:-----|:-----|:-----|:--------------------------------------------------------|:------------------------|:-------------------|:---------------------------------------------------------------|
| Deployment 2   | 2024-11-21 | Cloudy                      | ✅   | ✅   | ✅     | ✅        | ✅       | ✅      | /emlid/front, /emlid/back, /emlid/middle               | ✅                      | mcap_emlid_rosbag   | Stable signals                                                 |
| Deployment 3   | 2024-11-28 | Clear sky                   | ✅   | ❌   | ❌     | ✅        | ✅       | ❌      | /emlid/front, /emlid/left, /emlid/right                | ?                       | mcap_emlid_rosbag   | Stable signals                                                 |
| Deployment 4   | 2025-01-10 | Packed snow, sunny sky       | ✅   | ❌   | ✅     | ✅        | ❌       | ✅      | /emlid_new/front, /emlid_new/left, /emlid_new/right    | ❌                      | M2_emlid_rosbag     | Stable signals                                                 |
| Deployment 5   | 2025-01-29 | Heavy snow, clear sky        | ✅   | ✅   | ⚠️     | ✅        | ✅       | ✅      | /emlid/front, /emlid/left, /emlid/right                | ❌                      | 290125_emlid_M2     | Stable signals                                                 |
| Deployment 6   | 2025-03-10 | Snowing                      | ✅   | ✅   | ⚠️     | ✅        | ✅       | ✅      | /emlid/front, /emlid/left, /emlid/right                | ✅                      | M2_10march          | ❌ Unusable data from **15:50 → 16:45** (30 meters uncertainty) |

## Legend

- ✅ : Trajectory or topic available
- ❌ : Not available
- ?  : Unknown or unverified
- ⚠️ : Alternative run track

## Logs
