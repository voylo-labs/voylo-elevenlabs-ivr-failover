# Voylo + ElevenLabs: IVR with Multi-Transport Failover

Protect your ElevenLabs quota while ensuring 100% call completion. This production-ready VoyloML app demonstrates enterprise patterns: IVR menu, multi-transport failover, and automatic human fallback.

**Time to deploy:** 15 minutes  
**Prerequisites:** 
- Voylo trunk with ElevenLabs destinations ([create one](https://voylo.ai/app))
- Human agent phone number for fallback
- Audio files hosted (or use our defaults)

## 🎯 What This Solves

**The Problem:** 
- A single caller can drain your ElevenLabs monthly quota in hours
- UDP transport occasionally drops packets
- AI agents sometimes go offline
- Some callers explicitly want humans

**The Solution:**
This app implements defense in depth:
1. **Rate limiting** at the number level (configured in Voylo Console)
2. **IVR menu** lets callers choose AI or human upfront
3. **Multi-transport failover** (UDP → TCP → TLS) ensures AI availability
4. **Automatic human fallback** if all AI transports fail

## 🔄 Call Flow

```
Inbound Call
    │
    ▼
[Welcome + Menu] ─┬─ Press 1 ──► AI Agent (with failover)
                  │
                  └─ Press 2 ──► Human Agent
                  
AI Agent Path:
  Try UDP → Fail? → Try TCP → Fail? → Try TLS → Fail? → Human

Human Path:
  Dial PSTN → No answer? → "Nobody available" → Hangup
```

## 🚀 Quick Start

### 1. Configure Your Trunk

In [Voylo Console](https://voylo.ai/app):

1. Create an Inbound Trunk
2. Add ElevenLabs destinations in order:
   - Destination 1: `sip:elevenlabs@inbound_udp` (fastest)
   - Destination 2: `sip:elevenlabs@inbound_tcp` (reliable)
   - Destination 3: `sip:elevenlabs@inbound_tls` (secure)
3. Copy your Trunk ID

### 2. Customize the App

Edit `app.xml` and replace:
- `YOUR_TRUNK_ID` - Your inbound trunk UUID
- `YOUR_OUTBOUND_NUMBER` - Your Voylo number with outbound enabled (E.164)
- `YOUR_HUMAN_AGENT_NUMBER` - Human fallback phone (E.164)

### 3. Deploy

**Option A: Static XML**
1. Copy the entire `app.xml` contents
2. In Voylo Console → Applications → Create/Edit
3. Choose "Static XML" and paste
4. Save

**Option B: Action URL**
1. Host `app.xml` at any HTTPS endpoint
2. In Voylo Console → Applications → Create/Edit  
3. Choose "Action URL" and enter your URL
4. Save

### 4. Set Rate Limiting

In Voylo Console → Numbers → [Your Number]:
- Set `inbound_throttle_max_per_min` to your desired limit
- Blocked calls will hear busy signal (no XML execution, no quota burn)

### 5. Test

1. Call your number
2. Press 1 for AI (will use ElevenLabs)
3. Press 2 for human (will dial your configured number)
4. Invalid digits get a re-prompt
5. No input defaults to AI

## 📁 Audio Files

This app uses pre-recorded audio for professional quality. Files are hosted at:
`https://voylo.s3.ap-south-1.amazonaws.com/[filename].wav`

| File | Script | When Played |
|------|--------|-------------|
| `welcome.wav` | "Welcome to Voylo. Press 1 for our AI assistant. Press 2 for a human." | Initial greeting |
| `reprompt.wav` | "Press 1 for AI, or press 2 for a human." | After invalid input |
| `invalid-digit.wav` | "Invalid selection." | Wrong digit pressed |
| `ai-failover.wav` | "Our AI assistant is unavailable. Connecting you to a human." | All AI transports failed |
| `nobody-available.wav` | "All agents are busy. Please call back later." | Human didn't answer |

To use custom audio:
1. Generate audio using ElevenLabs or any TTS
2. Convert to 8kHz mono WAV: `ffmpeg -i input.mp3 -ar 8000 -ac 1 -sample_fmt s16 output.wav`
3. Host on any HTTPS server
4. Update URLs in `app.xml`

## 🔧 VoyloML Patterns Used

| Pattern | Purpose | How It Works |
|---------|---------|--------------|
| `<Flow id="">` + `<Redirect>` | In-document routing | No external callbacks needed |
| `<Switch on="Digits">` | IVR branching | Routes based on DTMF input |
| `<Dial action="">` | Failover handling | Makes `DialStatus` available |
| Trunk destinations | Multi-transport | Voylo tries each sequentially |
| Number-level rate limit | Quota protection | Blocks before XML execution |

## 📊 Monitoring

Check your trunk logs in Voylo Console to see:
- Which transport was used (UDP/TCP/TLS)
- Failover attempts
- Call duration per leg
- Rate limit blocks

## 🎛️ Advanced Customization

### Add More IVR Options
```xml
<Case value="3">
  <Redirect>#route-to-sales</Redirect>
</Case>
<Case value="4">
  <Redirect>#route-to-support</Redirect>
</Case>
```

## 🐛 Troubleshooting

**IVR doesn't play audio**
- Check audio files are accessible via HTTPS
- Verify WAV format: 8kHz, mono, 16-bit PCM

**AI never connects**
- Verify trunk has ElevenLabs destinations configured
- Check ElevenLabs agent is mapped to your number
- Review trunk logs for specific errors

**Human fallback doesn't ring**
- Verify outbound is enabled on your Voylo number
- Check E.164 format includes country code

## 📝 License

MIT - Use this pattern in production.

## 🤝 Support

- **Issues**: Report bugs in this repo
- **Discussions**: Share patterns and get help
- **Docs**: Full VoyloML reference at [voylo.ai/docs](https://voylo.ai/docs)