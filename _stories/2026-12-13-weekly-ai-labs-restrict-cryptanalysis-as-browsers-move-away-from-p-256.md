---
{
 "layout": "story",
 "title": "AI labs restrict cryptanalysis as browsers move away from P-256",
 "kind": "story",
 "section": "What mattered",
 "edition": "weekly",
 "edition_url": "/2026/12/13/weekly/",
 "date": "2026-12-13 08:00:00 +0300",
 "summary": "A week after OpenAI and Anthropic said their models had found weaknesses in deployed cryptography, Anthropic barred Claude from work on new attacks and the NSA said it is not trying to slow the labs. Google and Microsoft plan to change default trust for certificate authorities with P-256 keys by March 2027.",
 "body": [
  "On 5 December OpenAI and Anthropic said in a joint statement that unreleased models had independently found mathematical weaknesses in cryptography that protects the internet. They did not name the algorithms and have not published the methods, saying the findings do not affect NIST’s post-quantum standards and are not an immediate public threat. The New York Times later reported that elliptic-curve cryptography is involved and that the attack needs no quantum computer.",
  "The policy response came fast. Reuters reported on 6 December that the National Security Agency (NSA) is weighing security clearances for researchers doing AI-assisted cryptanalysis and early access to significant findings. On 8 December the agency said it works with AI companies against foreign espionage and denied slowing their work. The same day Anthropic changed its usage policy to prohibit using Claude to develop new or improved ways to break widely used cryptography, or to solve the mathematical problems its security rests on. The company said the safeguards may block some legitimate research in number theory and complexity theory.",
  "Industry is moving without waiting for details. According to SecurityWeek, Chrome and Edge plan to change default trust by March 2027 so that sites relying on certificate authorities with ECDSA P-256 keys get warnings, and Microsoft intends to remove trust in P-256 root certificates for Windows in February 2027."
 ],
 "why": "A large share of web certificates and signatures rests on a curve whose security is now openly in doubt, while the mathematics stays private.",
 "sources": [
  {
   "name": "Anthropic: usage policy update on cryptanalysis",
   "url": "https://claude.com/changelog/cyber-safeguards-cryptanalysis"
  },
  {
   "name": "Reuters: NSA weighing restrictions",
   "url": "https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/"
  },
  {
   "name": "Al Jazeera: NSA statement",
   "url": "https://www.aljazeera.com/news/2026/12/8/us-surveillance-agency-pledges-to-work-with-ai-firms-against-foreign-actors"
  },
  {
   "name": "SecurityWeek: browsers move away from P-256",
   "url": "https://www.securityweek.com/openai-anthropic-confirm-cryptographic-flaws-as-browsers-move-away-from-p-256/"
  },
  {
   "name": "Science News",
   "url": "https://sciencenews.org/article/ai-internet-security-encryption-data"
  }
 ],
 "published": "2026-12-08",
 "topics": [
  "AI policy",
  "AI safety",
  "Mathematics"
 ],
 "image": "/assets/og/2026-12-13-weekly-ai-labs-restrict-cryptanalysis-as-browsers-move-away-from-p-256.png"
}
---
