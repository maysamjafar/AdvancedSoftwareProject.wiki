# External Feature Integration: WhatsApp Messaging

## Overview

The integration with WhatsApp messaging allows users to send and receive messages via WhatsApp using the application. This feature leverages the WhatsApp Web API for communication.

## Implementation Details

### WhatsApp Client Initialization

The WhatsApp client is initialized using the `whatsapp-web.js` library. This client is responsible for handling communication with the WhatsApp Web API.

```javascript
const { Client } = require("whatsapp-web.js")
const qrcode = require("qrcode-terminal")

const whatsappclient = new Client()

whatsappclient.on("qr", (qr) => qrcode.generate(qr, { small: true }))
whatsappclient.on("ready", () => console.log("Client is ready!"))

whatsappclient.on("message", async (msg) => {
    try {
        if (process.env.PROCCESS_MESSAGE_FROM_CLIENT && msg.from != "status@broadcast") {
            const contact = await msg.getContact()
            console.log(contact, msg.from)
        }
    } catch (error) {
        console.error(error)
    }
})
module.exports = whatsappclient







# Sending Messages
Messages can be sent via the `/message` endpoint using a POST request. The whatsappclient.sendMessage() function is utilized for sending messages.
router.post("/", (req, res) => {
  whatsappclient.sendMessage(req.body.phoneNumber, req.body.message);
  res.send();
})
# Router Configuration
The integration is configured within the main application router. The `/message` endpoint is used to send messages via WhatsApp.

const express = require('express');
const bodyParser = require('body-parser');
const whatsappclient = require("./services/WhatsappClient.js")
const messageRouter = require("./routes/messageRouter.js")

whatsappclient.initialize()

const app = express();
const PORT = 3005;
app.use(bodyParser.json());
app.use("/massage", messageRouter);
app.get("/", (req, res) => {
  console.log("test");
  res.send("Hello from home page");
});
app.listen(PORT, () => console.log(`server running`));
