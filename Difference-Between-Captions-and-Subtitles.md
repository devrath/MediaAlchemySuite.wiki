<html><head></head><body><p>The terms <strong>captions</strong> and <strong>subtitles</strong> are often used interchangeably

Feature | Captions | Subtitles
-- | -- | --
Purpose | Accessibility for the deaf or hard-of-hearing | Translation for people who can hear but don’t understand the spoken language
Includes | Spoken dialogue and non-dialogue sounds (e.g., [music], [laughter], [door creaks]) | Only spoken dialogue
Language | Typically in the same language as the audio | Typically in a different language from the audio
Contextual Info | Yes – includes speaker IDs, sound effects, etc. | No – just spoken text
Audience | Deaf, hard-of-hearing viewers | Foreign-language speakers
File Types (Examples) | .srt, .vtt (with sound descriptors) | .srt, .vtt (dialogue only)
Role Flags in ExoPlayer / Media3 | C.ROLE_FLAG_CAPTION | C.ROLE_FLAG_SUBTITLE


<hr>
<h3>🧠 In Simple Terms:</h3>
<ul>
<li>
<p><strong>Captions</strong> = Full audio <strong>transcription</strong>.</p>
</li>
<li>
<p><strong>Subtitles</strong> = <strong>Translation</strong> of speech.</p>
</li>
</ul>
<hr>
<h3>🛠️ In Android Media3 Context</h3>
<p>When selecting text tracks via <code inline="">TrackSelectionParameters</code>, you can choose based on role:</p>
<pre><code class="language-kotlin">.setPreferredTextRoleFlags(C.ROLE_FLAG_CAPTION or C.ROLE_FLAG_SUBTITLE)
</code></pre>
<p>Use:</p>
<ul>
<li>
<p><code inline="">C.ROLE_FLAG_CAPTION</code> if targeting accessibility.</p>
</li>
<li>
<p><code inline="">C.ROLE_FLAG_SUBTITLE</code> if targeting translated dialogue.</p>
</li>
</ul>
<hr>
</body></html>