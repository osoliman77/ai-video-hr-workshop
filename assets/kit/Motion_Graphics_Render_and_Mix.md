# Motion graphics: render and mix commands (what Claude runs for you)

Frames to silent video (24 fps):
    ffmpeg -framerate 24 -i frames/%04d.jpg -c:v libx264 -crf 17 -pix_fmt yuv420p silent.mp4

Voice-over only:
    ffmpeg -i silent.mp4 -i voice.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -shortest voice_only.mp4

Voice + music bed (music ducks under the voice), normalized:
    ffmpeg -i silent.mp4 -i voice.wav -i music.mp3 -filter_complex "[2:a]volume=0.5[m];[m][1:a]sidechaincompress=threshold=0.03:ratio=8:attack=20:release=400[d];[1:a][d]amix=inputs=2:duration=first,loudnorm=I=-16:TP=-1.5[a]" -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k final.mp4

Measure where each narration line starts (silences):
    ffmpeg -i voice.wav -af silencedetect=noise=-35dB:d=0.35 -f null -

No ffmpeg or code tool in your Claude plan? Ask Claude for the HTML file, play it full screen, record the screen, and finish voice and music in CapCut.
