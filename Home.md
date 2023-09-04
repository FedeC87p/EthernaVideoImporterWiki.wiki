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
  
Through JSON data upload, it is possible to import video sources from either local files on your computer or URLs of .m3u8 sources. Additionally, you can specify an image to be used as a thumbnail, which can be uploaded locally or fetched from a URL. It's important to note that the Thumbnail field is optional and can be left empty. The other mandatory fields include Id, Title, and Description. The Id field will be used as a key to check if the data is already present in our index. If it already exists the old data will be modified, otherwise a new one will be added to the index as new  
We will now provide sample jsons showing how to correctly fill in the required fields, and how it is possible to use both local and remote resources

```Json
[
    {
        "Id": "ID_00001",
        "Title": "Ethereum in 30 minutes by Vitalik Buterin",
        "Description": "Visit the https://archive.devcon.org/ to gain access to the entire library of Devcon talks with the ease of filtering, playlists, personalized suggestions, decentralized access on Swarm, IPFS and more.",
        "VideoFilePath": "/home/fedec87p/Etherna/Demo_Importer_Json/Ethereum in 30 minutes by Vitalik Buterin.mp4",
        "ThumbnailFilePath": "https://fastly.picsum.photos/id/1/5000/3333.jpg?hmac=Asv2DU3rA_5D1xSe22xZK47WEAN0wjWeFOhzd13ujW4"
    },
    {
        "Id": "ID_00002",
        "Title": "Composability and Gamification",
        "Description": "Web3 tech provides features that have been practically unexplored by game designers. Games use DeFi mechanics, or self-custody and P2P marketplace mechanics, but few have used composability to create new game experiences for incentivization.",
        "VideoFilePath": "Composability and Gamification.mp4",
        "ThumbnailFilePath": ""
    },
    {
        "Id": "ID_00003",
        "Title": "Sample Stream m3u8",
        "Description": "This is a sample for download a stream m3u8 with URL",
        "VideoFilePath": "https://demo.unified-streaming.com/k8s/features/stable/video/tears-of-steel/tears-of-steel.ism/.m3u8",
        "ThumbnailFilePath": "thumb.jpg"
    }
]
```  
  
In order to launch the import it will be necessary to specify the path where the configuration json is present. In my example the file is located in the folder /home/fedec87p/Etherna/Demo_Importer_Json/ and its name is VideoList.json So I'll run the command:
```Bash
./evi json /home/fedec87p/Etherna/Demo_Importer_Json/VideoList.json
```
  
With this example we will import 3 videos.   
1. The first video specifies the VideoFilePath path as an absolute URL present on your computer, while the image for the ThumbnailFilePath is taken via a remote url.  
2. The second video uses a relative path, meaning that the "Composability and Gamification.mp4" file must be located in the usual folder where the import json was selected (/home/fedec87p/Etherna/Demo_Importer_Json/Demo_Importer_Json). While the ThumbnailFilePath field has been left blank, so no image will be loaded.  
3. In the third video, a remote m3u8 URL was specified while the image was specified as relative, so the thumb.jpg file should be located  at (/home/fedec87p/Etherna/Demo_Importer_Json/Demo_Importer_Json)

The console will show us the progress of the import  
  
  ![JsonImporter_3Ok](https://github.com/FedeC87p/EthernaVideoImporterWiki/assets/58514549/59edad8a-3f35-47a8-a611-caef6841eb58)

