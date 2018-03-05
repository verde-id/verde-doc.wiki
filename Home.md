The verde project has 3 repositories. verde-ethereum, verde-idp-example, 
and verde-rp-example.
It has been tested with OS X and Linux.

To run everything you can do the following.

1. mkdir verde
2. git clone https://github.com/verde-id/verde-idp-example
3. git clone https://github.com/verde-id/verde-ethereum
4. git clone https://github.com/verde-id/verde-rp-example
5. Go to each directory and follow the setup instructions in each directory.
6. Start 3 terminals or xterms.
7. In 1st terminal, run this command. 

    cd verde-ethereum
    npm start
    aaa
    bbb
    ccc


    src/greenBoxApi/busInterface.js -> build/greenBoxApi/busInterface.js
    src/greenBoxApi/index.js -> build/greenBoxApi/index.js
    src/index.js -> build/index.js
    src/web/server.js -> build/web/server.js
    IDP Web Server is running. Listening to port 8181
    createUser 0x5b9a4c2e5130093c578532d82c23efc4e33de776


8. In 2nd terminal, run this command.

    cd verde-idp-example
    CONFIG_FILE=../verde-ethereum/verde-config.json SERVEPORT=8181 npm start

You should see something like this

    IDP Web Server is running. Listening to port 8181
    createUser 0x5b9a4c2e5130093c578532d82c23efc4e33de776



9. In 3rd terminal, run this command.

    cd verde-rp-example
    CONFIG_FILE=../verde-ethereum/verde-config.json SERVERORT=8182 npm start

10. Open one of your browser tab to connect to IDP http://localhost:8181

11. Open one of your browser tab to connect to RDP http://localhost:8182

Click on verify your identification. Go back to to IDP and click on approve or deny.
Watch the result on RDP web site.

To repeat this experiment the second time, repeat step 10-11. If you stop IDP, RP,
and blockchain service, restart from step 6.