Command to run java program by ignoring ssl certificates: <br>
`mvn clean install -U -Djavax.net.ssl.trustStoreType=KeychainStore`

To see the queries in console when you run the program: <br>
`spring:` <br>
  `jpa:` <br>
    `show-sql: true` <br>
    `properties:` <br>
      `hibernate:` <br>
        `format_sql: true` <br>

