# Description
Conductor is a script designed to play a list of Timeline Objects and can be added to a Unity Game Object.

# Variables
`public double CurrentSongTime` - The progress of the song counted in seconds.

`public double CurrentBeat` - The beat.

`public bool IsPlaying` - Whether the Conductor is playing the list or not.

`public double secPerBeat` - The time in seconds needed for the beat the progress.

`public List<TimelineObject> TimelineObjects` - The lists of Timeline Objects it will be playing.

# Functions
`public void PlaySong()` - Start the song.

`public void UpdateBPM(double newBPM, double eventTimestamp)` - Updates the BPM. `eventTimestamp` is where you fill in the time when the BPM got changed in seconds.