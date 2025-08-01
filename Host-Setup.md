For the hosts in the lab, we'll want the following:

# Windows 10

**OS:** Enterprise preferred (Pro OK)

**Important:** The Windows VM needs to be able to access the internet

**Installed:**
- [ ] Windows Defender **disabled**
- [ ] `pasvc` service **disabled**
- [ ] OpenEDR 2.5.1 installed
  - See [OpenEDR-Installation-2.5.1-Win64.msi](https://github.com/ComodoSecurity/openedr/releases/download/release-2.5.1/OpenEDR-Installation-2.5.1-Win64.msi)
  - Run installer
  - Set the Comodo EDR Service to Automatic + start it
- [ ] MS Visual Studio 2022 Community edition
  - I tested via [this release](https://c2rsetup.officeapps.live.com/c2r/downloadVS.aspx?sku=community&channel=Release&version=VS2022)
  - [ ] Configure however you can with basic needs to compile EDRSandBlast (from GH, see above)
    - Specifically `EDRSandblast_CLI`
  - [ ] LNK on desktop
- [ ] Filebeat installed
  - Tested w/Filebeat 9.1.0 (from [here](https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-9.1.0-windows-x86_64.msi))
  - [ ] Monitoring `C:\ProgramData\edrsvc\log\output_events\*` and directing to the Ubuntu ELK server via the server's IP address (see below)
  - See [SettingFileBeat.md](https://github.com/ComodoSecurity/openedr/blob/main/getting-started/SettingFileBeat.md)
- On Desktop:
  - [ ] GH clone of [EDRSandblast](https://github.com/wavestone-cdt/EDRSandblast) - master
  - [ ] Folder labeled "BYOVD" including the 3 drivers noted here:
    - [https://github.com/wavestone-cdt/EDRSandblast?tab=readme-ov-file#vulnerable-drivers](https://github.com/wavestone-cdt/EDRSandblast?tab=readme-ov-file#vulnerable-drivers)

# Ubuntu Elastic server

**OS:** Tested via Ubuntu 24.04.2 Desktop LTS
- Desktop, not Server

**Installed:**
- [ ] Elastic Stack 8.x
  - Elasticsearch
  - Kibana
  - Logstash
- [ ] Logstash configured to receive logs from Filebeat from Windows host (see above)
  - tl;dr `C:\ProgramData\edrsvc\log\output_events\*` from the Windows host should hit `edrsvc` index
- [ ] Kibana index named `edrsvc` pointing to the Elastic data set `edrsvc`