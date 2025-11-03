# Built-in Modules

### fs module

```
const fs = require("fs")

const result = fs.readFileSync("./text.txt", "utf-8")
console.log(result)

fs.readFile("./text.txt", "utf-8", (err, data) => {
   if (err) throw err
   console.log(data)
})

fs.writeFile("./hello.txt", "hello world\n", "utf-8", (err) => {
   if (err) throw err
   console.log("file is created")
})

fs.appendFile("./log.txt", "my name is mark", (err) => {
   if (err) throw err
   console.log("creates new file or adds data to an existing one")
})

fs.rename("text.txt", "newText.txt", (err) => {
   if (err) throw err
   console.log("file is renamed")
})

fs.unlink("./log.txt", (err) => {
   if (err) throw err
   console.log("file is deleted")
})

console.log(fs.existsSync("./hello.txt"))

fs.mkdir("newFolder/nestedFolder", { recursive: true }, (err) => {
   if (err) throw err
   console.log("folder created")
})


fs.rm("newFolder", { recursive: true, force: true }, (err) => {
   if (err) throw err
   console.log("folder deleted")
})

fs.readdir(".", (err, files) => {
   if (err) throw err
   console.log("directory contents:", files)
})
```

### path module

```
console.log(__dirname)
console.log(__filename)

const os = require("os")
console.log(os.type(), os.version(), os.homedir())

const path = require("path")
console.log(path.join(__dirname, "newFolder", "text.txt"))
console.log(path.resolve("newFolder", "text.txt"))
console.log(path.basename(__filename))
console.log(path.dirname(__filename))
console.log(path.extname(__filename))
console.log(path.parse(__filename))
console.log(path.sep)
console.log(path.isAbsolute("/server/newFolder/text.txt"))
console.log(path.isAbsolute("newFolder/text.txt"))
```

### http/https module

```
const http = require("http")
const PORT = process.env.PORT || 3500
const fs = require("fs")
const path = require("path")

// https module works exactly the same, but you need SSL certificates

const server = http.createServer((req, res) => {
   const filePath = path.join(__dirname, "text.txt")

   if (req.url === "/" && req.method === "GET") {
      res.writeHead(200, { "Content-Type": "text/html" })
      res.end("hello world")
   } else if (req.url === "/text" && req.method === "GET") {
      fs.promises.readFile(filePath)
         .then(result => {
            res.writeHead(200, { "Content-Type": "text/html" })
            res.end(result)
         })
         .catch(err => {
            res.writeHead(404)
            res.end()
         })
   }
})

server.listen(PORT, () => console.log(`Server is running on port: ${PORT}`))
```

### events module is already explained in github repo

### stream module is already explained in github repo

### buffer module

```
const buffer = Buffer.from("hello world")

console.log(buffer)
console.log(buffer.toString())

const fs = require("fs")
const stream = fs.createReadStream("text.txt")

stream.on("data", chunk => {
   console.log(`Chunk type: ${typeof chunk}; Is Buffer: ${Buffer.isBuffer(chunk)}; Chunk: ${chunk.toString()}; `)
})
```

### crypto module

```
const crypto = require("crypto")

console.log(crypto.createHash("sha256").update("password").digest("hex"))
console.log(crypto.createHash("sha256", "secret-key").update("password").digest("hex"))
console.log(crypto.randomBytes(64).toString("hex"))
// Symmetric Encryption & Decryption (AES)
// Asymmetric Encryption (RSA)
// Signing and Verifying Data (Digital Signatures)
crypto.pbkdf2("myPassword", "salt", 100000, 64, "sha512", (err, derivedKey) => {
   if (err) throw err
   console.log(derivedKey.toString("hex"))
})
```

### util module provides utility functions that help with many things. promisify is already explained in github repo

### process module

```
console.log(process.pid, process.version, process.platform)

console.log(process.argv)

require("dotenv").config()
console.log(process.env.PORT, process.env.NODE_API_KEY)

const func = () => {
   const random = Math.floor(Math.random() * 2)

   if (random === 0) {
      // nothing will run below this
      process.exit(0)
   } else {
      console.log("app is still running")
   }
}
func()

console.log(process.cwd())
console.log(process.memoryUsage())
console.log(process.uptime())

process.on("exit", (code) => {
   console.log(code) // When the process is about to finish
})

process.on("uncaughtException", (err) => {
   console.log(`Uncaught error: ${err}`) // When your code throws an error that’s not caught
   process.exit(1)
})

process.on("SIGINT", () => {
   console.log("catch interrupt signal Ctrl + C") // Triggered when you press Ctrl + C in terminal
   process.exit()
})
```
