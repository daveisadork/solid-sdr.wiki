# Secure Contexts

## What is a secure context?

A [Secure Context](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts) refers to a website being accessed in such a way that your web browser considers the connection reasonably secure and private. In a practical terms, this means one of two things:

1. The address is considered local (i.e. on the same machine as your browser), for example:
   - http://localhost:8080
   - http://127.0.0.1:8080
   - http://sdr.localhost
2. The page is being served over HTTPS (regardless of whether the certificate is actually valid), for example:
   - https://solidsdr.local
   - https://192.168.1.225

## Why does SolidSDR require a Secure Context?

To quote [MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts):

> Some APIs on the web are very powerful, giving an attacker the ability to do the following and more:
> - Invade a user's privacy.
> - Get low-level access to a user's computer.
> - Get access to data such as user credentials.

As such, access to these [powerful APIs](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts/features_restricted_to_secure_contexts) is only granted in Secure Contexts. SolidSDR relies on several of these APIs, including:

- [WebRTC](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API) for all communications with the radio
- [Media Capture and Streams API](https://developer.mozilla.org/en-US/docs/Web/API/Media_Capture_and_Streams_API) for audio features
- [Web MIDI](https://developer.mozilla.org/en-US/docs/Web/API/Web_MIDI_API) for MIDI controller support
- [SharedArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer) for DAX passthrough
- And more

## How do I serve SolidSDR in a Secure Context?

If you only want to use SolidSDR from the same machine where `solid-sdr-server` is running, then you don't need to do anything, http://localhost:8080 (or whatever port you've configured the server to use) will work just fine. However, if you want to access SolidSDR on a different machine than the one where `solid-sdr-server` is running, including over the internet, then you'll need to make sure it's served using HTTPS. The best way to do that is using a reverse proxy.

### What is a reverse proxy?

Think of it as an adapter. Your browser wants an HTTPS connection, but `solid-sdr-server` only supports HTTP, so the reverse proxy is the adapter that sits in between:

```mermaid
  graph LR
      Browser -->|HTTPS| RP[Reverse Proxy]
      RP -->|HTTP| Server[solid-sdr-server]
```

### Why doesn't `solid-sdr-server` support HTTPS directly?

It could, but that would mean you would be responsible for coming up with a certificate for it to use and configuring the server to use it yourself. If you're already bringing your own certificate, you're likely already using a more advanced reverse proxy setup anyway. Remote access, certificates, and network configuration are big topics that are really outside the scope of SolidSDR. Offloading those responsibilities to a reverse proxy lets us focus on radio communication and features.

### How do I set up a reverse proxy for SolidSDR?

This is a _very_ large topic with infinite possible configurations, but we'll focus on a single recommended solution: [Caddy](https://caddyserver.com).