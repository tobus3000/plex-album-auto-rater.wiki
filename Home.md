Welcome to the plex-album-auto-rater wiki!

## Development Notes

Step | Command | Notes
-- | -- | --
Clone repo | `git clone https://github.com/tobus3000/plex-album-auto-rater.git && cd plex-album-auto-rater` | Use main branch or checkout a specific release
Checkout branch/tag | `git checkout maingit checkout v1.0.3` | Optional: switch to development or stable release
Build Docker image | `docker build -t tobotec/plex-album-auto-rater:v1.0.3 -t tobotec/plex-album-auto-rater:latest .` | Replace version with your current release
Run locally | `docker run --rm --env-file .env tobotec/plex-album-auto-rater:latest` | Test container before pushing
Login to Docker Hub | `docker login` | Required to push images
Push versioned image | `docker push tobotec/plex-album-auto-rater:v1.0.3` | Pushes specific release tag
Push latest image | `docker push tobotec/plex-album-auto-rater:latest` | Optional, convenient for testing
