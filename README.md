

# OpenAI Realtime Console

The **OpenAI Realtime Console** is a demo application that shows how to connect to the [OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime) using **WebRTC**. It provides a simple interface where you can send audio, text, and events to the API in real time, while receiving structured responses back from the model.

## How it works

1. **WebRTC Connection**

   * The console establishes a secure peer-to-peer WebRTC connection between your browser and the OpenAI Realtime API.
   * Media streams (microphone, audio output) and data channels (structured events, JSON messages) are transmitted over this connection.

2. **Realtime API Events**

   * All interaction happens through events.
   * For example:

     * Sending microphone input → `input_audio_buffer.append`
     * Receiving model-generated speech → `response.audio.delta`
     * Updating the UI → `response.output_text.delta`

3. **Function Calling**

   * The client can register functions that the model is allowed to call.
   * When the model determines a function is needed, it emits an event describing the call.
   * The client executes the function locally and returns results back to the model via events.

4. **Logging & Debugging**

   * A live event log panel shows all client and server events in raw JSON.
   * This helps developers understand exactly what’s being exchanged over the data channel.

5. **Frontend and Backend**

   * The UI is built with **React** (bundled with Vite).
   * The backend is a minimal **Express** server that handles authentication and serves the client app.
   * Once connected, most interaction flows directly between the browser and the Realtime API over WebRTC.
