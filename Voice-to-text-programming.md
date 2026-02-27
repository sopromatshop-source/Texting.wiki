<html>
<body>
<!--StartFragment--><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Here are 5 working Python programs that transform speech to text on PC:</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">1. Using <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">SpeechRecognition</code> + Google API (simplest, requires internet)</h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> speech_recognition </span><span class="token token" style="color: rgb(129, 0, 194);">as</span><span> sr
</span></span><span>
</span><span><span>recognizer </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> sr</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>Recognizer</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">with</span><span> sr</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>Microphone</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span> </span><span class="token token" style="color: rgb(129, 0, 194);">as</span><span> source</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"Speak now..."</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>    recognizer</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>adjust_for_ambient_noise</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>source</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>    audio </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> recognizer</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>listen</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>source</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">try</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    text </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> recognizer</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>recognize_google</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>audio</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">f"You said: </span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">{</span><span class="token token string-interpolation interpolation">text</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">}</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">except</span><span> sr</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>UnknownValueError</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"Could not understand audio"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">except</span><span> sr</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>RequestError </span><span class="token token" style="color: rgb(129, 0, 194);">as</span><span> e</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">f"API error: </span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">{</span><span class="token token string-interpolation interpolation">e</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">}</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Install:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">pip install SpeechRecognition pyaudio</code></p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">2. Using <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Whisper</code> by OpenAI (offline, highly accurate)</h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> whisper
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> sounddevice </span><span class="token token" style="color: rgb(129, 0, 194);">as</span><span> sd
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> numpy </span><span class="token token" style="color: rgb(129, 0, 194);">as</span><span> np
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> scipy</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>io</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>wavfile </span><span class="token token" style="color: rgb(129, 0, 194);">as</span><span> wav
</span></span><span>
</span><span><span>DURATION </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> </span><span class="token token" style="color: rgb(0, 128, 128);">5</span><span>  </span><span class="token token" style="color: rgb(110, 118, 135);"># seconds</span><span>
</span></span><span><span>SAMPLE_RATE </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> </span><span class="token token" style="color: rgb(0, 128, 128);">16000</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"Recording for 5 seconds..."</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>audio </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> sd</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>rec</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(179, 74, 0);">int</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>DURATION </span><span class="token token" style="color: rgb(20, 24, 31);">*</span><span> SAMPLE_RATE</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> samplerate</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span>SAMPLE_RATE</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> channels</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 128);">1</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> dtype</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 0);">'int16'</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>sd</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>wait</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span>wav</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>write</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"output.wav"</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> SAMPLE_RATE</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> audio</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span>model </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> whisper</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>load_model</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"base"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>result </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> model</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>transcribe</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"output.wav"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">f"Transcription: </span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">{</span><span class="token token string-interpolation interpolation">result</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">[</span><span class="token token string-interpolation interpolation" style="color: rgb(0, 128, 0);">'text'</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">]</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">}</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Install:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">pip install openai-whisper sounddevice scipy numpy</code></p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">3. Using <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Vosk</code> (offline, lightweight, fast)</h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> vosk
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> pyaudio
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> json
</span></span><span>
</span><span><span>model </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> vosk</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>Model</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>lang</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 0);">"en-us"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>recognizer </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> vosk</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>KaldiRecognizer</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>model</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> </span><span class="token token" style="color: rgb(0, 128, 128);">16000</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span>mic </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> pyaudio</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>PyAudio</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>stream </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> mic</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span class="token token" style="color: rgb(179, 74, 0);">open</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(179, 74, 0);">format</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span>pyaudio</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>paInt16</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> channels</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 128);">1</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> rate</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 128);">16000</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> </span><span class="token token" style="color: rgb(179, 74, 0);">input</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 128);">True</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> frames_per_buffer</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 128);">8192</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"Listening... Press Ctrl+C to stop."</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">try</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">while</span><span> </span><span class="token token" style="color: rgb(0, 128, 128);">True</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>        data </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> stream</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>read</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 128);">4096</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> exception_on_overflow</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 128);">False</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>        </span><span class="token token" style="color: rgb(129, 0, 194);">if</span><span> recognizer</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>AcceptWaveform</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>data</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>            result </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> json</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>loads</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>recognizer</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>Result</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>            </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">f"Recognized: </span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">{</span><span class="token token string-interpolation interpolation">result</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">[</span><span class="token token string-interpolation interpolation" style="color: rgb(0, 128, 0);">'text'</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">]</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">}</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">except</span><span> KeyboardInterrupt</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"Stopped."</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>    stream</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>stop_stream</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>    stream</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>close</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>    mic</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>terminate</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Install:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">pip install vosk pyaudio</code> + download a <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://murmurvt.com/">MurMur model</a></p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">4. Using <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Azure Cognitive Services</code> Speech SDK (cloud, enterprise-grade)</h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> azure</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>cognitiveservices</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>speech </span><span class="token token" style="color: rgb(129, 0, 194);">as</span><span> speechsdk
</span></span><span>
</span><span><span>AZURE_KEY </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> </span><span class="token token" style="color: rgb(0, 128, 0);">"your_azure_key"</span><span>
</span></span><span><span>AZURE_REGION </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> </span><span class="token token" style="color: rgb(0, 128, 0);">"your_region"</span><span>
</span></span><span>
</span><span><span>speech_config </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> speechsdk</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>SpeechConfig</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>subscription</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span>AZURE_KEY</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> region</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span>AZURE_REGION</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>audio_config </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> speechsdk</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>audio</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>AudioConfig</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>use_default_microphone</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 128);">True</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span>recognizer </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> speechsdk</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>SpeechRecognizer</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>speech_config</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span>speech_config</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> audio_config</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span>audio_config</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"Speak now..."</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>result </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> recognizer</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>recognize_once</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">if</span><span> result</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>reason </span><span class="token token" style="color: rgb(20, 24, 31);">==</span><span> speechsdk</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>ResultReason</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>RecognizedSpeech</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">f"Recognized: </span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">{</span><span class="token token string-interpolation interpolation">result</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">.</span><span class="token token string-interpolation interpolation">text</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">}</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">elif</span><span> result</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>reason </span><span class="token token" style="color: rgb(20, 24, 31);">==</span><span> speechsdk</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>ResultReason</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>NoMatch</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"No speech detected."</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">elif</span><span> result</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>reason </span><span class="token token" style="color: rgb(20, 24, 31);">==</span><span> speechsdk</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>ResultReason</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>Canceled</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">f"Error: </span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">{</span><span class="token token string-interpolation interpolation">result</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">.</span><span class="token token string-interpolation interpolation">cancellation_details</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">.</span><span class="token token string-interpolation interpolation">reason</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">}</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Install:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">pip install azure-cognitiveservices-speech</code></p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">5. Continuous real-time transcription to a text file using <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Whisper</code> + <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">sounddevice</code></h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">python</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-python" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> whisper
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> sounddevice </span><span class="token token" style="color: rgb(129, 0, 194);">as</span><span> sd
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> numpy </span><span class="token token" style="color: rgb(129, 0, 194);">as</span><span> np
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> scipy</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>io</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>wavfile </span><span class="token token" style="color: rgb(129, 0, 194);">as</span><span> wav
</span></span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">import</span><span> os
</span></span><span>
</span><span><span>model </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> whisper</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>load_model</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"small"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>DURATION </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> </span><span class="token token" style="color: rgb(0, 128, 128);">5</span><span>
</span></span><span><span>SAMPLE_RATE </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> </span><span class="token token" style="color: rgb(0, 128, 128);">16000</span><span>
</span></span><span><span>OUTPUT_FILE </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> </span><span class="token token" style="color: rgb(0, 128, 0);">"transcription.txt"</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"Real-time transcription started. Press Ctrl+C to stop."</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">try</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">while</span><span> </span><span class="token token" style="color: rgb(0, 128, 128);">True</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>        audio </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> sd</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>rec</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(179, 74, 0);">int</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>DURATION </span><span class="token token" style="color: rgb(20, 24, 31);">*</span><span> SAMPLE_RATE</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> samplerate</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span>SAMPLE_RATE</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> channels</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 128);">1</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> dtype</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 0);">'int16'</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>        sd</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>wait</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>        wav</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>write</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"temp.wav"</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> SAMPLE_RATE</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> audio</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span>        result </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> model</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>transcribe</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"temp.wav"</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> fp16</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 128);">False</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>        text </span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span> result</span><span class="token token" style="color: rgb(43, 48, 59);">[</span><span class="token token" style="color: rgb(0, 128, 0);">"text"</span><span class="token token" style="color: rgb(43, 48, 59);">]</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>strip</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span>        </span><span class="token token" style="color: rgb(129, 0, 194);">if</span><span> text</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>            </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">f"&gt;&gt; </span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">{</span><span class="token token string-interpolation interpolation">text</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">}</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span><span>            </span><span class="token token" style="color: rgb(129, 0, 194);">with</span><span> </span><span class="token token" style="color: rgb(179, 74, 0);">open</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>OUTPUT_FILE</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> </span><span class="token token" style="color: rgb(0, 128, 0);">"a"</span><span class="token token" style="color: rgb(43, 48, 59);">,</span><span> encoding</span><span class="token token" style="color: rgb(20, 24, 31);">=</span><span class="token token" style="color: rgb(0, 128, 0);">"utf-8"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span> </span><span class="token token" style="color: rgb(129, 0, 194);">as</span><span> f</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>                f</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>write</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span>text </span><span class="token token" style="color: rgb(20, 24, 31);">+</span><span> </span><span class="token token" style="color: rgb(0, 128, 0);">"\n"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span>        os</span><span class="token token" style="color: rgb(43, 48, 59);">.</span><span>remove</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token" style="color: rgb(0, 128, 0);">"temp.wav"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span><span>
</span></span><span>
</span><span><span></span><span class="token token" style="color: rgb(129, 0, 194);">except</span><span> KeyboardInterrupt</span><span class="token token" style="color: rgb(43, 48, 59);">:</span><span>
</span></span><span><span>    </span><span class="token token" style="color: rgb(129, 0, 194);">print</span><span class="token token" style="color: rgb(43, 48, 59);">(</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">f"\nStopped. Transcription saved to </span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">{</span><span class="token token string-interpolation interpolation">OUTPUT_FILE</span><span class="token token string-interpolation interpolation" style="color: rgb(43, 48, 59);">}</span><span class="token token string-interpolation" style="color: rgb(0, 128, 0);">"</span><span class="token token" style="color: rgb(43, 48, 59);">)</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Install:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">pip install openai-whisper sounddevice scipy numpy</code></p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Quick comparison:</strong></p>
<div class="overflow-x-auto w-full px-2 mb-6">
# | Library | Internet needed | Accuracy | Speed
-- | -- | -- | -- | --
1 | SpeechRecognition + Google | Yes | Good | Fast
2 | Whisper (offline) | No | Excellent | Medium
3 | Vosk | No | Good | Very fast
4 | Azure SDK | Yes | Excellent | Fast
5 | Whisper continuous | No | Excellent | Medium

</div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">For fully offline use, <strong>Whisper</strong> or <strong>Vosk</strong> are the best choices. For quick prototyping, <strong>SpeechRecognition</strong> is the easiest to get running.</p><!--EndFragment-->
</body>
</html>Here are 5 working Python programs that transform speech to text on PC:

1. Using SpeechRecognition + Google API (simplest, requires internet)
pythonimport speech_recognition as sr

recognizer = sr.Recognizer()

with sr.Microphone() as source:
    print("Speak now...")
    recognizer.adjust_for_ambient_noise(source)
    audio = recognizer.listen(source)

try:
    text = recognizer.recognize_google(audio)
    print(f"You said: {text}")
except sr.UnknownValueError:
    print("Could not understand audio")
except sr.RequestError as e:
    print(f"API error: {e}")
Install: pip install SpeechRecognition pyaudio

2. Using Whisper by OpenAI (offline, highly accurate)
pythonimport whisper
import sounddevice as sd
import numpy as np
import scipy.io.wavfile as wav

DURATION = 5  # seconds
SAMPLE_RATE = 16000

print("Recording for 5 seconds...")
audio = sd.rec(int(DURATION * SAMPLE_RATE), samplerate=SAMPLE_RATE, channels=1, dtype='int16')
sd.wait()

wav.write("output.wav", SAMPLE_RATE, audio)

model = whisper.load_model("base")
result = model.transcribe("output.wav")
print(f"Transcription: {result['text']}")
Install: pip install openai-whisper sounddevice scipy numpy

3. Using Vosk (offline, lightweight, fast)
pythonimport vosk
import pyaudio
import json

model = vosk.Model(lang="en-us")
recognizer = vosk.KaldiRecognizer(model, 16000)

mic = pyaudio.PyAudio()
stream = mic.open(format=pyaudio.paInt16, channels=1, rate=16000, input=True, frames_per_buffer=8192)

print("Listening... Press Ctrl+C to stop.")
try:
    while True:
        data = stream.read(4096, exception_on_overflow=False)
        if recognizer.AcceptWaveform(data):
            result = json.loads(recognizer.Result())
            print(f"Recognized: {result['text']}")
except KeyboardInterrupt:
    print("Stopped.")
    stream.stop_stream()
    stream.close()
    mic.terminate()
Install: pip install vosk pyaudio + download a [MurMur model](https://murmurvt.com/es/)

4. Using Azure Cognitive Services Speech SDK (cloud, enterprise-grade)
pythonimport azure.cognitiveservices.speech as speechsdk

AZURE_KEY = "your_azure_key"
AZURE_REGION = "your_region"

speech_config = speechsdk.SpeechConfig(subscription=AZURE_KEY, region=AZURE_REGION)
audio_config = speechsdk.audio.AudioConfig(use_default_microphone=True)

recognizer = speechsdk.SpeechRecognizer(speech_config=speech_config, audio_config=audio_config)

print("Speak now...")
result = recognizer.recognize_once()

if result.reason == speechsdk.ResultReason.RecognizedSpeech:
    print(f"Recognized: {result.text}")
elif result.reason == speechsdk.ResultReason.NoMatch:
    print("No speech detected.")
elif result.reason == speechsdk.ResultReason.Canceled:
    print(f"Error: {result.cancellation_details.reason}")
Install: pip install azure-cognitiveservices-speech

5. Continuous real-time transcription to a text file using Whisper + sounddevice
pythonimport whisper
import sounddevice as sd
import numpy as np
import scipy.io.wavfile as wav
import os

model = whisper.load_model("small")
DURATION = 5
SAMPLE_RATE = 16000
OUTPUT_FILE = "transcription.txt"

print("Real-time transcription started. Press Ctrl+C to stop.")

try:
    while True:
        audio = sd.rec(int(DURATION * SAMPLE_RATE), samplerate=SAMPLE_RATE, channels=1, dtype='int16')
        sd.wait()
        wav.write("temp.wav", SAMPLE_RATE, audio)

        result = model.transcribe("temp.wav", fp16=False)
        text = result["text"].strip()

        if text:
            print(f">> {text}")
            with open(OUTPUT_FILE, "a", encoding="utf-8") as f:
                f.write(text + "\n")

        os.remove("temp.wav")

except KeyboardInterrupt:
    print(f"\nStopped. Transcription saved to {OUTPUT_FILE}")
Install: pip install openai-whisper sounddevice scipy numpy

Quick comparison:
#LibraryInternet neededAccuracySpeed1SpeechRecognition + GoogleYesGoodFast2Whisper (offline)NoExcellentMedium3VoskNoGoodVery fast4Azure SDKYesExcellentFast5Whisper continuousNoExcellentMedium
For fully offline use, Whisper or Vosk are the best choices. For quick prototyping, SpeechRecognition is the easiest to get running.