# inc-incident-handling-fx
InCommon Incident Handling Framework document in asciidoc format
## Prerequisites
1. ruby >=2.1.0
2. asciidoctor
3. asciidoctor-pdf
## Rendering
### HTML
`
asciidoctor main.adoc -o docs/index.html  
git commit docs/index.html  
git push origin master  
`
To view the rendered HTML, visit: https://github.internet2.edu/pages/internet2/inc-incident-handling-fx/  
### PDF
`
asciidoctor-pdf main.adoc -o pdf/inc-security-incident-handling-framework.pdf  
`
