# Music Transfer

A web application for transferring playlists from Yandex Music to Spotify. The backend reads the source playlist, searches Spotify for matching tracks and adds the matches to a playlist in the user's account.

## My role

I led a team of four and worked on the Java backend. My contributions included the [playlist parser](transfer/src/main/java/com/spotify_app/transfer/parser/YmParser.java) and the [Spring controller](transfer/src/main/java/com/spotify_app/transfer/controller/SpotifyController.java) that handles Spotify requests.

## Interface

![Music Transfer interface 1](https://github.com/user-attachments/assets/f3051e4f-6a2e-4372-8962-3aa593ae29f2)

![Music Transfer interface 2](https://github.com/user-attachments/assets/3ec2b02b-6dbb-4788-a352-9fc810d00d50)

![Music Transfer interface 3](https://github.com/user-attachments/assets/87318d9e-d352-432e-8e4a-97ff50d7e099)

## Running locally

The project uses Java 21, Spring Boot, the Maven wrapper, React and Vite. The backend serves the compiled frontend on port 8080.

1. Register an application in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard). Set a permitted callback URI that matches `redirect.server.ip` in the [Spring configuration](transfer/src/main/resources/application.properties). The original project uses a local callback at `/api/callback`. Check the [current redirect URI requirements](https://developer.spotify.com/documentation/web-api/concepts/redirect_uri) before signing in.
2. Set `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET` in the environment of the Java process or your IDE's run configuration. See [.env.example](.env.example) for the names. Spring reads the environment directly. Keep the secret out of the frontend, tracked files and screenshots.
3. From the repository root, rebuild the frontend if you have changed it.

```sh
cd transfer/frontend
npm ci
npm run build
cd ../..
```

4. Start the backend from the repository root.

```sh
cd transfer
sh mvnw spring-boot:run
```

On Windows use `mvnw.cmd spring-boot:run` in the `transfer` directory. Open [the local application](http://localhost:8080). For development, `npm run dev` in `transfer/frontend` starts Vite on port 5173 and proxies `/api` to the backend.

## Limitations

This is a university team project. Track matching depends on catalogue availability and metadata. Changes to the source website or Spotify's application policies can affect the transfer.
