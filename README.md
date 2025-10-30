$CREATE_RELEASE()

cd $FORGE_RELEASE_DIRECTORY

npm ci --audit false
npm run build

$ACTIVATE_RELEASE()

# Start or reload the PM2 process after activation...
pm2 start /home/forge/.pm2-conf/site-2912064.json || pm2 reload site-2912064 --update-env
pm2 save
