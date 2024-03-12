## Directly entering refs
Action:
```yaml
- name: Build ISO
  uses: jasonn3/build-container-installer@main
  id: build
  with:
    flatpak_remote_name: flathub
    flatpak_remote_url: https://flathub.org/repo/flathub.flatpakrepo
    flatpak_remote_refs: app/org.videolan.VLC/x86_64/stable runtime/org.kde.Platform/x86_64/5.15-23.08
```
Docker:
```bash
docker run --privileged --volume ./:/github/workspace/ ghcr.io/jasonn3/build-container-installer:main \
          FLATPAK_REMOTE_NAME=flathub \
          FLATPAK_REMOTE_URL=https://flathub.org/repo/flathub.flatpakrepo \
          FLATPAK_REMOTE_REFS="app/org.videolan.VLC/x86_64/stable runtime/org.kde.Platform/x86_64/5.15-23.08"
```