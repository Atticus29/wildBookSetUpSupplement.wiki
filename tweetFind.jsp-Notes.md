# tweetFind.jsp Notes

* A TwitterAssetStore must be created the first time this is run so i can access it
* myShepherd.getPM().makePersisten({TwitterAssetStoreName}) is called after creation
* Upon subsequent runs, TwitterAssetStore.find() can be called to find the asset store instead of creating it
* (line 44) rtn.put("sinceId", sinceId): adds the sinceId to the json string returned by the function