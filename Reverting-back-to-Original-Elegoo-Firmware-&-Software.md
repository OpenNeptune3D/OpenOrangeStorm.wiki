## Image
If you haven't touched the Klipper Firmware on the MCUs (you haven't actively tried to flash them), but tried to put OpenOrangeStorm on your machine, you'll need to flash the stock image onto the eMMC memory and perform the next steps too.

For the image, visit [Elegoos official release repository](https://github.com/ELEGOO-3D/OrangeStorm-Giga-Image/releases) and download the ZIP file.
This image needs to be flashed to the eMMC via Rufus as described in [Getting Started with OpenOrangeStorm](https://github.com/OpenNeptune3D/OpenOrangeStorm/wiki), section <ins>Flashing OpenOrangeStorm</ins>.

After flashing, reinsert the eMMC onto the board, but don't turn the machine ON yet! Proceed with the next section.


## Install/repair stock Klipper version
If you updated Klipper via Fluidd, or did something else where Klipper gives you one error after the other, it's best to use the recovery package to get everything back working again.

Fix package can be downloaded here:
[https://drive.google.com/drive/folders/1MpNFKX49odtSycQgL1nVpnnoTToYNCVV?usp=sharing](https://emea01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdrive.google.com%2Fdrive%2Ffolders%2F1MpNFKX49odtSycQgL1nVpnnoTToYNCVV%3Fusp%3Dsharing&data=05%7C02%7C%7C487939bce4964158fbcf08dcf4e301cc%7C84df9e7fe9f640afb435aaaaaaaaaaaa%7C1%7C0%7C638654503057149177%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=MILJzUuft9qxy3xZ6VlxZnoD37eEPdBGq1937kxblRA%3D&reserved=0)  
This is the official download link Elegoo gave me. It looks sketchy, but it's save. We would have preferred to upload the package to this discussion, but it's too big.

Extract the contese and copy it to a FAT32 formatted USB drive. Get sure that the directories are as follows:  
`E:\ELEGOO_UPDATE_DIR\packages`  
Drive letter "E" is just an example and in `ELEGOO_UPDATE_DIR` should be two files: a `.tar` and a `.deb` file.

Done that, insert the USB stick into a USB port on the printer, and switch it on. Wait 1-3 minutes.
If everything went well, the machine should now work again.