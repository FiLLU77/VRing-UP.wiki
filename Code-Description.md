
# Create AI Object

## scrip.cs


### Random AI object
    Bots = GameObject.FindGameObjectsWithTag("Bot");
***

### Call function to repeat
    InvokeRepeating("spawnEnemy" ...
***
### spawnPoint is a range about each point
     void spawnEnemy() {
            spawnPoint.x = UnityEngine.Random.Range(-40-level, -70-level);
	    spawnPoint.y = 0.1f;
            spawnPoint.z = UnityEngine.Random.Range(-60+level, -76);

	    GameObject oneOfTheBots = GameObject.FindGameObjectWithTag ("Bot");
	    Instantiate(oneOfTheBots, spawnPoint, Quaternion.identity);
	    amount++;	

	    CancelInvoke ();
        }

***