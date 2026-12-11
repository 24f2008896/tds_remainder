For a future assignment with the same bundle format, yes: update assignment.json with the new title, page URL, bundle URL, and a new baseline filename. Then add that assignment’s current question IDs and titles in the baseline file you named. The checker compares the bundle with that baseline, so changing only assignment.json won’t provide the baseline for a new assignment.
To get the questions use:
```js
Object.fromEntries([...document.querySelectorAll('details[data-question]')].map(d=>[
  d.dataset.question,
  d.querySelector('summary span.flex-grow-1').innerText.replace(/\s*\(\d+ marks?\)\s*$/,'').trim()
]))
```
The questions.json file should be in the format: 
```json
{
  "q-rag-colosseum-server": "RAG Colosseum: 20-Probe Deployment Gauntlet (50-Passage Knowledge Base)",
  "q-ollama-faiss-rank-correlation-server": "Dual Embedding Alignment: Ollama, FAISS, and Rank Correlation",
  "q-ball-tracker-server": "Track the red ball",
  "q-harness-safety-router-server": "Harness Engineering: Contextual Safety and Model Routing",
  "q-time-use-review-server": "Time Use Charts: which data story would you share?"
}
```
To enable save on any page use:
```js
document.querySelectorAll('[data-question]').forEach(el=>{
  const body = el.querySelector('.card-body') || el;
  if(!el.querySelector('.valid-feedback')){
    const d=document.createElement('div');
    d.className='valid-feedback';
    body.append(d);
  }
  if(!el.querySelector('.invalid-feedback')){
    const d=document.createElement('div');
    d.className='invalid-feedback';
    body.append(d);
  }
});
```
