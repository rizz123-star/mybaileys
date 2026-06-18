# mybaileys 🚀

[![NPM Version](https://img.shields.io/npm/v/@rizzx/baileys.svg?style=flat-square)](https://www.npmjs.com/package/@rizzx/baileys)
[![Telegram Contact](https://img.shields.io/badge/Telegram-Contact-blue?style=flat-square&logo=telegram)](https://t.me/slxughhter)

An enhanced, stable, and feature-rich WhatsApp Web API library built on top of the robust Baileys framework. This version includes premium built-in helper functions, improved session persistence, automated cryptographic desync recovery, and simplified interactive messages.

---

## Key Features & Advantages

*   **Custom Pairing Codes**: Connect using custom pairing codes (e.g. `RIZZXBOT`) instead of random ones.
*   **Anti-Logout**: Automatic cryptographic desync recovery (`bad mac` error handler) by auto-reuploading prekeys.
*   **Media Transcoder**: Convert any image/video to stickers, or audio to native voice notes automatically.
*   **Native Flow Buttons & Lists**: Send copy buttons, sheets, and single/multi-selection lists seamlessly.
*   **Status/Story Manager**: Read and react to contact statuses automatically or manually.
*   **Smart Bulk Sender**: Broadcast messages safely with randomized intervals to minimize spam triggers.
*   **View-Once Recovery**: Easily extract and unwrap view-once media back into standard messages.

---

## Installation

Install the library along with its peer dependencies:

```bash
npm install @rizzx/baileys jimp sharp link-preview-js qrcode-terminal
```

*Note: Ensure you have **FFmpeg** installed on your system path to utilize the automatic media transcoder.*

---

## Getting Started

Initialize the socket connection and set up the event handlers:

```javascript
const makeWASocket = require('@rizzx/baileys').default;
const { useMultiFileAuthState } = require('@rizzx/baileys');

async function connectToWhatsApp() {
    const { state, saveCreds } = await useMultiFileAuthState('auth_info');
    
    const sock = makeWASocket({
        auth: state,
        printQRInTerminal: true // Enable QR code in terminal
    });

    sock.ev.on('creds.update', saveCreds);

    sock.ev.on('connection.update', (update) => {
        const { connection, lastDisconnect, qr } = update;
        if (connection === 'close') {
            const shouldReconnect = lastDisconnect?.error?.output?.statusCode !== 401;
            if (shouldReconnect) connectToWhatsApp();
        } else if (connection === 'open') {
            console.log('Successfully connected to WhatsApp!');
        }
    });

    sock.ev.on('messages.upsert', async (m) => {
        const msg = m.messages[0];
        if (!msg.message) return;
        
        // Your message handler logic here
    });
}

connectToWhatsApp();
```

---

## Exclusive Helper Methods

This modification includes native helpers directly available on the `sock` instance:

### 1. Send Media as Webp Sticker
Automatically converts any local image/video or Buffer into a standard 512x512 webp sticker:
```javascript
await sock.sendAsSticker(jid, "./photo.png", { quoted: msg });
```

### 2. Send Audio as Voice Note
Converts any audio file/video to the `.opus` format and sends it as a blue-microphone voice note:
```javascript
await sock.sendAsVoiceNote(jid, "./audio.mp3");
```

### 3. Smart Bulk Sender (Anti-Spam)
Sends multiple messages sequentially with randomized delay intervals:
```javascript
const bulkMessages = [
    { jid: "628xxx@s.whatsapp.net", content: { text: "Hello!" } },
    { jid: "629xxx@s.whatsapp.net", content: { text: "Good morning!" } }
];

// Sends with a random delay between 3 to 6 seconds per message
await sock.sendBulk(bulkMessages, [3000, 6000]);
```

### 4. Auto-Reject Call Handler
Denies incoming voice/video calls and alerts the caller:
```javascript
sock.ev.on('call', async (callEvent) => {
    const call = callEvent[0];
    if (call.status === 'offer') {
        await sock.handleAutoRejectCall(call, "Calls are disabled. Please use text chat only.");
    }
});
```

### 5. WhatsApp Status (Story) Reader & Reactor
Easily read status updates and send status reactions:
```javascript
sock.ev.on('messages.upsert', async (m) => {
    const msg = m.messages[0];
    if (msg.key.remoteJid === 'status@broadcast') {
        // Mark status as read
        await sock.readStatus(msg.key);
        // Send a ❤️ reaction to the status
        await sock.reactStatus(msg.key, '❤️');
    }
});
```

### 6. View-Once Media Unwrapper
Extracts the raw content of view-once messages to save or download them:
```javascript
const cleanMessage = sock.unwrapViewOnce(msg.message);
if (cleanMessage.imageMessage) {
    // Media is now formatted as a regular imageMessage
    console.log("Extracted view-once image!");
}
```

---

## Advanced Message Examples

### 1. Album Message (Multiple Images)
Send multiple images grouped in a single album container:
```javascript
await sock.sendMessage(jid, { 
    albumMessage: [
        { image: { url: "https://example.com/image1.jpg" }, caption: "First slide" },
        { image: { url: "https://example.com/image2.jpg" }, caption: "Second slide" }
    ] 
}, { quoted: msg });
```

### 2. Event Invitation Message
Create and send WhatsApp event cards:
```javascript
await sock.sendMessage(jid, { 
    eventMessage: { 
        isCanceled: false, 
        name: "Community Meeting", 
        description: "Discussing local library projects", 
        location: { 
            degreesLatitude: 0, 
            degreesLongitude: 0, 
            name: "Virtual Hub" 
        }, 
        joinLink: "https://call.whatsapp.com/video/meeting123", 
        startTime: Math.floor(Date.now() / 1000).toString(), 
        endTime: Math.floor((Date.now() + 3600000) / 1000).toString(), 
        extraGuestsAllowed: true 
    } 
}, { quoted: msg });
```

### 3. Interactive Messages with Native Flow
Send high-conversion interactive templates like selection lists, buttons, and bottom sheets:
```javascript
await sock.sendMessage(jid, {    
    interactiveMessage: {      
        header: "Rizzx Bot Menu",
        title: "Main Directory",      
        footer: "Please select an option below",      
        image: { url: "https://example.com/cover.jpg" },      
        nativeFlowMessage: {        
            messageParamsJson: JSON.stringify({          
                limited_time_offer: {            
                    text: "Special Promo",            
                    url: "https://t.me/slxughhter",            
                    copy_code: "RIZZX50",            
                    expiration_time: Date.now() + 86400000          
                }       
            }),        
            buttons: [          
                {            
                    name: "single_select",            
                    buttonParamsJson: JSON.stringify({              
                        title: "Explore Features",              
                        sections: [                
                            {                  
                                title: "Bot Services",                  
                                highlight_label: "Popular",                  
                                rows: [                    
                                    {                      
                                        title: "Order Status",                      
                                        description: "Check progress of your orders",                      
                                        id: "row_order_status"                    
                                    },
                                    {                      
                                        title: "Customer Care",                      
                                        description: "Connect with support",                      
                                        id: "row_support"                    
                                    }                  
                                ]                
                            }              
                        ],              
                        has_multiple_buttons: true            
                    })          
                },          
                {            
                    name: "cta_copy",            
                    buttonParamsJson: JSON.stringify({              
                        display_text: "Get Invite Code",              
                        id: "invite_code_btn",              
                        copy_code: "XYZ123ABC"            
                    })          
                }        
            ]      
        }    
    }  
}, { quoted: msg });
```

---

## Technical Support & Credits

*   **Builder / Maintainer**: rizzx
*   **Telegram Support**: [t.me/slxughhter](https://t.me/slxughhter)
*   **Original Framework**: [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys)

Thank you for choosing **mybaileys** for your WhatsApp automation solutions!
