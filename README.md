# Rick Steves Audio Tour Transcripts

Machine-generated transcripts of all 64 free [Rick Steves audio tours](https://www.ricksteves.com/watch-read-listen/audio/audio-tours), produced with [`mlx-whisper`](https://github.com/ml-explore/mlx-examples/tree/main/whisper) using the `mlx-community/whisper-large-v3-turbo` model.

The audio is © Rick Steves' Europe and remains freely available from the [official source](https://www.ricksteves.com/watch-read-listen/audio/audio-tours) and the Rick Steves Audio Europe app. These transcripts are unofficial and unaffiliated; they are provided for research, accessibility, and search use cases. If you find errors, open an issue — Whisper is excellent but not perfect, especially with proper nouns and multilingual snippets.

## What's here

For each tour, two files in `transcripts/`:

- `<tour>.txt` — flat-text transcript.
- `<tour>.json` — structured transcript with per-segment timestamps:
  ```json
  {
    "source": "...",
    "model": "mlx-community/whisper-large-v3-turbo",
    "language": "en",
    "metadata": { "title": "...", "source_url": "..." },
    "segments": [
      { "id": 0, "start": 0.0, "end": 2.56, "text": "Vienna City Walk." },
      ...
    ]
  }
  ```

## Tours by region

### Austria & Germany
- [vienna-city-walk](transcripts/vienna-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/vienna-city-walk.mp3)
- [vienna-st-stephens-cathedral](transcripts/vienna-st-stephens-cathedral.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/vienna-st-stephens-cathedral.mp3)
- [vienna-ringstrasse-tram-tour](transcripts/vienna-ringstrasse-tram-tour.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/vienna-ringstrasse-tram-tour.mp3)
- [salzburg-town-walk](transcripts/salzburg-town-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/salzburg-town-walk.mp3)
- [berlin-city-walk](transcripts/berlin-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/berlin-city-walk.mp3)
- [berlin-prenzlauer-berg-walk](transcripts/berlin-prenzlauer-berg-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/berlin-prenzlauer-berg-walk.mp3)
- [germany-best-of-rhine](transcripts/germany-best-of-rhine.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/germany-best-of-rhine.mp3)
- [munich-city-walk](transcripts/munich-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/munich-city-walk.mp3)
- [rothenburg-town-walk](transcripts/rothenburg-town-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rothenburg-town-walk.mp3)

### Britain & Ireland
- [london-westminster](transcripts/london-westminster.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/london-westminster.mp3)
- [london-british-museum](transcripts/london-british-museum.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/london-british-museum.mp3)
- [london-st-pauls-cathedral](transcripts/london-st-pauls-cathedral.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/london-st-pauls-cathedral.mp3)
- [london-historic-the-city-walk](transcripts/london-historic-the-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/london-historic-the-city-walk.mp3)
- [edinburgh-royal-mile](transcripts/edinburgh-royal-mile.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/edinburgh-royal-mile.mp3)
- [dublin-city-walk-one](transcripts/dublin-city-walk-one.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/dublin-city-walk-one.mp3)
- [dublin-city-walk-two](transcripts/dublin-city-walk-two.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/dublin-city-walk-two.mp3)

### Czech Republic
- [prague-city-walk](transcripts/prague-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/prague-city-walk.mp3)

### France
- [paris-champs-elysees](transcripts/paris-champs-elysees.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/paris-champs-elysees.mp3)
- [paris-historic-walk](transcripts/paris-historic-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/paris-historic-walk.mp3)
- [paris-louvre-museum](transcripts/paris-louvre-museum.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/paris-louvre-museum.mp3)
- [paris-orsay-museum](transcripts/paris-orsay-museum.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/paris-orsay-museum.mp3)
- [paris-pere-lachaise-cemetery](transcripts/paris-pere-lachaise-cemetery.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/paris-pere-lachaise-cemetery.mp3)
- [paris-rue-cler-walk](transcripts/paris-rue-cler-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/paris-rue-cler-walk.mp3)
- [paris-versailles](transcripts/paris-versailles.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/paris-versailles.mp3)

### Greece & Turkey
- [athens-city-walk](transcripts/athens-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/athens-city-walk.mp3)
- [athens-acropolis](transcripts/athens-acropolis.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/athens-acropolis.mp3)
- [athens-agora](transcripts/athens-agora.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/athens-agora.mp3)
- [athens-national-archaeological-museum](transcripts/athens-national-archaeological-museum.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/athens-national-archaeological-museum.mp3)
- [turkey-ancient-ephesus](transcripts/turkey-ancient-ephesus.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/turkey-ancient-ephesus.mp3)

### Italy
- [rome-colosseum](transcripts/rome-colosseum.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rome-colosseum.mp3)
- [rome-heart](transcripts/rome-heart.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rome-heart.mp3)
- [rome-jewish-ghetto](transcripts/rome-jewish-ghetto.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rome-jewish-ghetto.mp3)
- [rome-ostia-antica](transcripts/rome-ostia-antica.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rome-ostia-antica.mp3)
- [rome-pantheon](transcripts/rome-pantheon.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rome-pantheon.mp3)
- [rome-forum](transcripts/rome-forum.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rome-forum.mp3)
- [rome-sistine-chapel](transcripts/rome-sistine-chapel.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rome-sistine-chapel.mp3)
- [rome-st-peters-basilica](transcripts/rome-st-peters-basilica.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rome-st-peters-basilica.mp3)
- [rome-trastevere](transcripts/rome-trastevere.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rome-trastevere.mp3)
- [rome-vatican-museums](transcripts/rome-vatican-museums.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rome-vatican-museums.mp3)
- [rome-vatican-pinacoteca](transcripts/rome-vatican-pinacoteca.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/rome-vatican-pinacoteca.mp3)
- [florence-accademia-david](transcripts/florence-accademia-david.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/florence-accademia-david.mp3)
- [florence-bargello](transcripts/florence-bargello.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/florence-bargello.mp3)
- [florence-renaissance-walk](transcripts/florence-renaissance-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/florence-renaissance-walk.mp3)
- [florence-san-marco-museum](transcripts/florence-san-marco-museum.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/florence-san-marco-museum.mp3)
- [florence-uffizi-gallery](transcripts/florence-uffizi-gallery.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/florence-uffizi-gallery.mp3)
- [venice-frari-church](transcripts/venice-frari-church.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/venice-frari-church.mp3)
- [venice-grand-canal](transcripts/venice-grand-canal.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/venice-grand-canal.mp3)
- [venice-st-marks-basilica](transcripts/venice-st-marks-basilica.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/venice-st-marks-basilica.mp3)
- [venice-st-marks-square](transcripts/venice-st-marks-square.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/venice-st-marks-square.mp3)
- [assisi-town-walk](transcripts/assisi-town-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/assisi-town-walk.mp3)
- [assisi-basilica-st-francis](transcripts/assisi-basilica-st-francis.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/assisi-basilica-st-francis.mp3)
- [siena-city-walk](transcripts/siena-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/siena-city-walk.mp3)
- [milan-duomo-neighborhood](transcripts/milan-duomo-neighborhood.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/milan-duomo-neighborhood.mp3)
- [naples-archaeological-museum](transcripts/naples-archaeological-museum.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/naples-archaeological-museum.mp3)
- [naples-city-walk](transcripts/naples-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/naples-city-walk.mp3)
- [pompeii-tour](transcripts/pompeii-tour.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/pompeii-tour.mp3)

### Netherlands
- [amsterdam-city](transcripts/amsterdam-city.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/amsterdam-city.mp3)
- [amsterdam-red-light](transcripts/amsterdam-red-light.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/amsterdam-red-light.mp3)
- [amsterdam-jordaan](transcripts/amsterdam-jordaan.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/amsterdam-jordaan.mp3)

### Spain & Portugal
- [barcelona-city-walk](transcripts/barcelona-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/barcelona-city-walk.mp3)
- [barcelona-eixample-walk](transcripts/barcelona-eixample-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/barcelona-eixample-walk.mp3)
- [madrid-city-walk](transcripts/madrid-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/madrid-city-walk.mp3)
- [sevilla-city-walk](transcripts/sevilla-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/sevilla-city-walk.mp3)
- [lisbon-city-walk](transcripts/lisbon-city-walk.txt) — [audio](https://podcasts.ricksteves.com/audio-tours/lisbon-city-walk.mp3)
