```{
    id: "c85ef7d7" // uint32.tohex() profile id
    version:  "c85ef7d7" // uint32.tohex() profile version
    format: "c85ef7d7", // uint32.tohex() format version
    wallets: [  
        {
            id: "a6c85ef7d7c85ef7d7",  
            /* uint8.toHex+uin32.toHex+uint32.toHex :
            uint8.toHex : id in access section ( default profile id = 00 )
            uin32.toHex : address sequence number in the wallet 
            uin32.toHex : hd wallet id 
            */
            name: "6465662077616c6c6574",    // Disaply name in wallet list string(10) in hex format
            blockchain: "f7",      // uint8.toHex blockchain network id {00 - bitcoin, 01 - ethereum}
        }
    ]
    access: [
        {
            id: "a8" // uint8.toHex
            key: "00c85ef7d79691fe79573b1a7064c19c1a9819ebdbd1faaab1a8ec92344438aaf4",  // uint8.toHex{00 - private, 01-seed}+uint32.toHex 
        }
    ]
}```