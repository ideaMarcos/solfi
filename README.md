# SolFi Ear Trainer
 
SolFi Ear Trainer (for iPhone/iPad) is an ear training application for students of music to improve their listening skills. It contains some basic exercises used by many schools to teach their students. It assumes the user has some knowledge of music theory.

It contains three exercises:

1. *Pitch Dictation* - Given a tonic note, one or more notes are played sequentially. The user is asked to annotate the sequence using solfege or pitch names (for perfect pitch/absolute pitch). The user can choose up to four parts.
1. *Chord Identification* - Three or more notes from a specific key are played melodically or harmonically. The user is asked to choose from a given set of chords and inversions.
1. *Interval Identification* - Two notes are played melodically or harmonically. The user is asked to choose from a given set of intervals. This can be used to improve one's relative pitch skills.


<style>
.clip { margin: 1em 0 1.5em; }
.clip video, .clip img { display: block; max-width: 100%; height: auto; }
.clip-toggle { margin-top: .5em; padding: .3em 1em; font: inherit; color: #222; background: #fff; border: 1px solid #888; border-radius: 1em; cursor: pointer; }
.clip-toggle:focus-visible { outline: 3px solid #e8731a; outline-offset: 2px; }
</style>

## Pitch Dictation
This exercise will help improve your listening skills using solfege/pitch names. A melody is played and you must identify each note in the melody using the notes on top. Your answer for each note appears on the bottom. Once you finish, press `Verify` to validate your answer. If your answer is correct, a new melody is played. If it is incorrect, the incorrect notes will be highlighted in red and the correct answer will be shown beneath each incorrect note.

<figure class="clip">
<video data-name="Pitch Dictation" src="/media/pitch.mp4" poster="/media/pitch-poster.png" width="320" height="696" muted loop playsinline preload="none" role="img" aria-label="Pitch Dictation in use: after a melody plays, the notes Do, Mi, Sol, Fa, Re are tapped in and verified. The wrong notes turn red, the correct notes Re, Mi, Ti, Fa appear beneath them, and each correct note is outlined as the melody replays."><img src="/media/pitch-poster.png" width="320" height="696" alt="Pitch Dictation in use: after a melody plays, the notes Do, Mi, Sol, Fa, Re are tapped in and verified. The wrong notes turn red, the correct notes Re, Mi, Ti, Fa appear beneath them, and each correct note is outlined as the melody replays."></video>
</figure>

## Chord Identification
This exercise will help you distinguish between different chords. Chords can be played harmonically/melodically (by changing the bpm setting) and ascending/descending. Correct answers will cause a new chord to play. For incorrect answers, the correct answer will be shown.

<figure class="clip">
<video data-name="Chord Identification" src="/media/chords.mp4" poster="/media/chords-poster.png" width="320" height="696" muted loop playsinline preload="none" role="img" aria-label="Chord Identification in use: a chord plays and maj7 is chosen. The review shows My Answer, C maj7, beside the Correct Answer, C min6, on treble and bass staffs, with the differing notes in red and green. The correct chord replays, then a new question starts."><img src="/media/chords-poster.png" width="320" height="696" alt="Chord Identification in use: a chord plays and maj7 is chosen. The review shows My Answer, C maj7, beside the Correct Answer, C min6, on treble and bass staffs, with the differing notes in red and green. The correct chord replays, then a new question starts."></video>
</figure>

## Interval Identification
This exercise will help you distinguish between different intervals. Intervals can be played harmonically/melodically (by changing the bpm setting) and ascending/descending. Correct answers will cause a new interval to play. For incorrect answers, the correct answer will be shown.

<figure class="clip">
<video data-name="Interval Identification" src="/media/intervals.mp4" poster="/media/intervals-poster.png" width="320" height="696" muted loop playsinline preload="none" role="img" aria-label="Interval Identification in use: an interval plays and Perfect 5th is chosen. The review shows My Answer, Perfect 5th, beside the Correct Answer, Major 3rd, on staffs. The correct interval replays, then a new question starts."><img src="/media/intervals-poster.png" width="320" height="696" alt="Interval Identification in use: an interval plays and Perfect 5th is chosen. The review shows My Answer, Perfect 5th, beside the Correct Answer, Major 3rd, on staffs. The correct interval replays, then a new question starts."></video>
</figure>

## Keyboard
A keyboard helps with any exercise or just general practice. On iPhone, tap the piano icon at the top of the screen to open it full screen; on iPad it sits under each exercise. Use the arrows to move one key or one octave. When viewed from an exercise, the keyboard scrolls to the tonic note (or, for chords and intervals, to the lowest note played) and labels the keys with solfege, letters or intervals to match the exercise settings.

While you play, the bar above the keys names what you're holding: a note, an interval, or a chord with its inversion. After you answer a chord or interval, playing your answer or the correct one lights its keys. You can also play the keyboard from a MIDI keyboard, connected by cable or Bluetooth (see `Preferences` on the main menu).

<figure class="clip">
<video data-name="Keyboard" src="/media/piano.mp4" poster="/media/piano-poster.png" width="600" height="294" muted loop playsinline preload="none" role="img" aria-label="The full-screen keyboard on iPhone: a C major chord is played on a MIDI keyboard, the keys C4, E4 and G4 light up orange, and the bar above the keys reads C maj, Root Position."><img src="/media/piano-poster.png" width="600" height="294" alt="The full-screen keyboard on iPhone: a C major chord is played on a MIDI keyboard, the keys C4, E4 and G4 light up orange, and the bar above the keys reads C maj, Root Position."></video>
</figure>

## Statistics
Tap the chart icon in any exercise to see how accurate you are with each note, chord or interval (weakest first) and how you're improving day by day. Exercises also play the notes, chords and intervals you miss most a little more often.

<figure class="clip">
<video data-name="Statistics" src="/media/stats.mp4" poster="/media/stats-poster.png" width="320" height="696" muted loop playsinline preload="none" role="img" aria-label="Statistics for Chord Identification: accuracy bars for each chord, weakest first, from 7 at 52% to min6 at 98%, and a line chart of daily progress. Tapping OK closes the sheet and returns to the exercise."><img src="/media/stats-poster.png" width="320" height="696" alt="Statistics for Chord Identification: accuracy bars for each chord, weakest first, from 7 at 52% to min6 at 98%, and a line chart of daily progress. Tapping OK closes the sheet and returns to the exercise."></video>
</figure>

## FAQ
- **Q: I don't hear any sound from the application**
- A: Turn up the volume with the volume buttons. SolFi plays even when the phone is on silent.
- **Q: In Pitch Dictation, how do I choose which octaves the notes come from**
- A: In the preferences, set `Lowest Note` and `Highest Note`.
- **Q: In Pitch Dictation, how can I do perfect pitch training**
- A: In the preferences, set the `Note Name Type` setting to be `Letter`. That's it. Optionally, you can also change `Lowest Note`, `Highest Note` and `Tonic Note` settings as needed.
- **Q: In Chord/Interval Identification, how can I hear chords melodically**
- A: In the preferences, set the `Bpm` setting to be greater than 0.
- **Q: How do I start my statistics over**
- A: In an exercise's statistics, tap `Reset Statistics`. To clear every exercise at once, use `Reset All Statistics` in `Preferences` on the main menu.

## Contact
Email: RANDOMSTUFF -at- ACIDRAINSTORM -dot- COM

<script>
// Clips play only when the visitor hasn't asked for reduced motion; otherwise the poster stays.
// Each clip gets a Play/Pause button.
(function () {
  var reduce = window.matchMedia('(prefers-reduced-motion: reduce)');
  var videos = document.querySelectorAll('figure.clip video');
  videos.forEach(function (video) {
    var button = document.createElement('button');
    button.type = 'button';
    button.className = 'clip-toggle';
    video.parentNode.appendChild(button);
    function render() {
      var playing = !video.paused;
      button.textContent = playing ? 'Pause' : 'Play';
      button.setAttribute('aria-label', (playing ? 'Pause ' : 'Play ') + video.dataset.name + ' video');
    }
    button.addEventListener('click', function () {
      if (video.paused) { video.play().catch(render); } else { video.pause(); }
    });
    video.addEventListener('play', render);
    video.addEventListener('pause', render);
    render();
    if (!reduce.matches) { video.play().catch(render); }
  });
  reduce.addEventListener('change', function (event) {
    if (event.matches) { videos.forEach(function (video) { video.pause(); }); }
  });
})();
</script>
