
## Create AI Object

# scrip.cs
***
//create Random object 
 Bots = GameObject.FindGameObjectsWithTag("Bot");

***
//repeating
InvokeRepeating("spawnEnemy" ...

***
void spawnEnemy() {
//spawmPoint is a range about each point
        spawnPoint.x = UnityEngine.Random.Range(-40-level, -70-level);
		spawnPoint.y = 0.1f;
        spawnPoint.z = UnityEngine.Random.Range(-60+level, -76);

		GameObject oneOfTheBots = GameObject.FindGameObjectWithTag ("Bot");
		Instantiate(oneOfTheBots, spawnPoint, Quaternion.identity);
		amount++;
		
		CancelInvoke ();
	}

***
