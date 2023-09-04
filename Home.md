# Introduction: Etherna Video Importer
  
The Etherna Video Importer is a command-line application designed to empower users across Linux, Windows, and macOS platforms to effortlessly download YouTube Video, YouTube Channels or Locally Stored video files. With its seamless integration, users can then effortlessly upload these videos to the Etherna platform.  
  
## Download   
  
1. Download the "Triage API" service from [releases page](https://github.com/Etherna/etherna-video-importer/releases/) on GitHub. Make sure you download the latest version, but always check if there are any new released versions.
2. The guide below is based on a Unix operating system, but the same steps can be followed on Windows and Mac.
3. After downloading the package, the file to get is etherna-video-importer-v0.3.4-linuxselfcontained.tar.gz. This package has been chosen as "selfcontained", so you won't need to install the .NET runtime on the machine where the service will run. 
  
If you're using Windows or Mac, make sure you adapt the commands according to your operating system. You can use a file extraction tool such as 7-Zip or your system's built-in compression software to extract the contents of the etherna-video-importer-v0.3.4-linuxselfcontained.tar.gz   archive.

```BASH   
wget https://github.com/Etherna/etherna-video-importer/releases/download/v0.3.4/etherna-video-importer-v0.3.4-linuxselfcontained.tar.gz  
tar xzvf etherna-video-importer-v0.3.4-linuxselfcontained.tar.gz  
cd etherna-video-importer-v0.3.4-linuxselfcontained
```  
![DownloadTar](https://github.com/Etherna/etherna-video-importer/assets/58514549/683a63de-c82d-4bdc-a3d4-688ff01b6b56)

## FFMpeg  
  
The application requires FFMpeg. With the following step, we will check its presence on your PC.  

```BASH   
ffmpeg
```  
In case it is not found:  **Command 'ffmpeg' not found**   
![ffmpeg_notfound](https://github.com/Etherna/etherna-video-importer/assets/58514549/ec5cff65-32ea-40cc-b3c1-51ac40e2cd4b)  
We will proceed with the installation.  

```BASH   
sudo apt install ffmpeg
```  
  
![ffmpeg_installAPT](https://github.com/Etherna/etherna-video-importer/assets/58514549/8083c44d-99b9-48ad-89db-3625ecb3722d)  
Now that FFMpeg has been installed, we can proceed with importing the video.  
## Import Youtube Single Video  
  
In our example, we will download the video 'Ethereum in 30 minutes by Vitalik Buterin | Devcon Bogotá'. To do this, we will connect to YouTube in order to obtain the video's URL.  
  
![YoutubeUrl](https://github.com/Etherna/etherna-video-importer/assets/58514549/9d947adc-f047-41aa-a70f-410b0d1f079c)  
  
And here is our URL copied directly from the browser: **https://www.youtube.com/watch?v=UihMqcj-cqc&t=3s**  

To start the import, execute the following command:
  
```BASH   
./evi youtube-video https://www.youtube.com/watch?v=UihMqcj-cqc
```  
![PreLogin](https://github.com/FedeC87p/EthernaVideoImporterWiki/assets/58514549/fa281dbf-e80f-4670-8823-08766a50debd)

Your browser will open to allow you to log in to Etherna. The user with which you log in will be used for the import. (If you already have a logged-in user on the site, the browser won't open, and no action will be required.)  
  
![Login](https://github.com/Etherna/etherna-video-importer/assets/58514549/d6635005-3f0a-4716-a299-7d31ec750460)  
  
Enter your login credentials. At this point, the import process will begin, and you can monitor the progress by returning to the console application.  
  
![Logged](https://github.com/FedeC87p/EthernaVideoImporterWiki/assets/58514549/3808f272-55cd-4bca-b362-e20c4faef76c)

You can check the progress directly from the console  
   
![DownlEthImporter](https://github.com/FedeC87p/EthernaVideoImporterWiki/assets/58514549/37cb3137-3ea3-49fc-9e65-9443844d16b2)
  
## Import Youtube Channel  
To import all the videos of a youtube channel retrieve the url of the channel  

![YouCHannelLink](https://github.com/FedeC87p/EthernaVideoImporterWiki/assets/58514549/bcffc342-e659-4351-af41-d84535ccb212)

In our example the channel to download is https://www.youtube.com/@EthereumFoundation so we will launch the importer like this

```BASH   
./evi youtube-channel https://www.youtube.com/@EthereumFoundation
```  
  
All the videos within the channel will be imported, and you will be able to see the download list directly from the console  
  
![Channels](https://github.com/FedeC87p/EthernaVideoImporterWiki/assets/58514549/7f93756a-4c58-48e0-a2a0-eac339e3d2dd)

## Bulk Import from Json  
  
