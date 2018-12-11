I started to notice - maybe related to SD card wear - that some images were glitched in different zones, and when analyzing the audio files, the audio just got muted for a couple of seconds

![Audio glitch](https://i.imgur.com/oXVD8n9.png)

As the CPU had low load, I started to investigate I/O stuff. For now I created a 100M RAMFS partition to store audio files. I just store them, process the image and delete