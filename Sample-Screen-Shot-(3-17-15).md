 

Got it working after adding in the additional routing for the static paths. I also had to specifically tell express to listen for a port, it didn't seem to want to respond on port 3000 which is the default isn't it?

I'll check in my changes (sans my explicit port listening) and I guess we can consider Story 1 done. 
Changes:
- Merged index_swf.ejs and index.ejs
- Removed style.css from index.ejs (conflict in body padding rules)
- Added static paths for stylesheets, javascript, and images. This can be changed if there's a better approach.

Next step would be to move the working version into the new angular configuration and move on to story 2.
