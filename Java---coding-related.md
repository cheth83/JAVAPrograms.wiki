Command to run java program by pointing certificates to look in keychain: <br>
`mvn clean install -U -Djavax.net.ssl.trustStoreType=KeychainStore`

Command to run java program by ignoring ssl certificates: <br>
`mvn clean install -Dmaven.wagon.http.ssl.insecure=true`




To see the queries in console when you run the program: <br>
`spring:` <br>
  `jpa:` <br>
    `show-sql: true` <br>
    `properties:` <br>
      `hibernate:` <br>
        `format_sql: true` <br>

