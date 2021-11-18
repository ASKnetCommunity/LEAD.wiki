
## processing by LEAD maintainer

- open the issue containing the new profile data
- create a new file in LEAD/_profiles/ named "year-month-day-surname-name.md", for example "2021-10-07-Timm-Wille.md"
- copy the template (see below) into the new file
- move image from github usercontent (link is in the issue) to LEAD/assets/images/profiles/NAME-HERE/
    - you will need to create a new folder with the name of the new peer. To create a new folder using the github website, you need to create a temporary file, as github doesn't show empty folders. Navigate to LEAD/assets/images/profiles/, click on "add file", and in the filed for the name of the new file, first type the name of the new peer and type the character / which will create the folder. As name for the new file you can just put "temp" (file should be deleted after the picture is uploaded). 
    - download the image from the url provided in the issue
    - rename the image to the name of the new peer
    - upload it into the new folder
    - delete the "temp" file
    - write new image URL into template
    - it is also possible to have additional images in the description. For this, the images also need to be uploaded to LEAD/assets/images/profiles/ in the above mentioned manner. The images can then be included in the description text via markup and the github link. 
- copy the rest of the information separately from the issue into the new file
    - if the contact options "facebook" or "instagram" have the full name instead of the username, look the person up on facebook/instagram and copy the username instead. Otherwise the links on the profile won't work. 
    - when copying the information about skills, keep in mind: each skill has it's own line, and it's just necessary to copy the number. If no number or 0 has been given by the peer, nothing needs to be changed. If for example **65** was given, in the respective line the part `value: '0%'}` needs to be changed to `value: '65%'}`
    - when copying the description text, check if it is written in proper markdown (for example, between two paragraphs there always needs to be an empty line, otherwise it is shown as one paragraph without any wordwrap)
    

template of the profile code:

    ---
    layout: profile
    title:  "NAME_HERE"
    image: "/assets/images/profiles/NAME_HERE/NAME_HERE.jpg"
    country: COUNTRY_HERE
    region: REGION_HERE
    hub: HUB_HERE
    mail: 
    phone: 
    whatsapp: 
    website: 
    telegram: 
    github: 
    twitter: 
    facebook: 
    instagram: 
    mastodon: 
    wikifab:
    skills:
      - {name: Web, color: '#fdb157', value: '0%'}
      - {name: Software, color: '#9473e6', value: '0%'}
      - {name: Hardware, color: '#bdecf6', value: '0%'}
      - {name: Community, color: '#ffbcaa', value: '0%'}
      - {name: Organizational Development, color: '#fdb157', value: '0%'}
      - {name: Media and Art, color: '#9473e6', value: '0%'}
      - {name: Data Security, color: '#bdecf6', value: '0%'}
      - {name: Open Source, color: '#ffbcaa', value: '0%'}
      - {name: Repair, color: '#fdb157', value: '0%'}
    gallery:
      - url: assets/images/profiles/NAME_HERE/NAME_HERE.jpg
      - url: assets/images/profiles/NAME_HERE/NAME_HERE.jpg
      - url: assets/images/profiles/NAME_HERE/NAME_HERE.jpg
    ---
    DESCRIPTION_HERE

