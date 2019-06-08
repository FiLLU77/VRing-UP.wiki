
# Create AI Object

### scrip.cs
> Random AI object

     Bots = GameObject.FindGameObjectsWithTag("Bot");
> Call function to repeat

    InvokeRepeating("spawnEnemy" ...
> spawnPoint is a range about each point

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

# Handle the MYO

### Box4android.cs
> Recognition according to environment (Android or Unity Console)

    #if UNITY_ANDROID && !UNITY_EDITOR
                myo = _androidMyo;
                _androidMyo.GetComponent<MtbMyo>().OnPose -= Myo_OnPose;
                _androidMyo.GetComponent<MtbMyo>().OnPose += Myo_OnPose;
    #else
            myo = _normalMyo;
    #endif

> Motion recognition in myo

    void Myo_OnPose(Thalmic.Myo.Pose pose)
    {
        ThalmicMyo thalmicMyo = myo.GetComponent<ThalmicMyo>();

        flamethrow.SetActive(false);
        hitbox.SetActive(false);

        if (pose == Pose.Fist)
            {
                //thalmicMyo.Vibrate(VibrationType.Medium);
                if (flameON)
                {
                    flamethrow.SetActive(true);
                    hitbox.SetActive(true);
                }
                else if (gunON)
                {
                    //instantiate new bullet here
                    GameObject newBullet = Instantiate(bullet, bullet.transform.position, bullet.transform.rotation) as GameObject;
                    newBullet.SetActive(true);
                    newBullet.GetComponent<Rigidbody>().AddForce(bullet.transform.forward * 2000);
                    Physics.IgnoreCollision(transform.root.GetComponent<Collider>(), newBullet.GetComponent<Collider>(), true);
                    Destroy(newBullet, 1.0f);
                }

                ExtendUnlockAndNotifyUserAction(thalmicMyo);

                // Change material when wave in, wave out or double tap poses are made.
            }
        else if (pose == Pose.WaveIn)
            {
                GetComponent<Renderer>().material = waveInMaterial;
                flameON = false;
                gunON = true;

                ExtendUnlockAndNotifyUserAction(thalmicMyo);
            }
        else if (pose == Pose.WaveOut)
            {
                GetComponent<Renderer>().material = waveOutMaterial;
                gunON = false;
                flameON = true;

                ExtendUnlockAndNotifyUserAction(thalmicMyo);
            }

            if (pose == Pose.Fist){
                result_fist++;
            }
            else if (pose == Pose.WaveIn){
                result_win++;
            }
            else if (pose == Pose.WaveOut){
                result_wout++;
            }
    }

***

# VR GUI

### main_GUI.cs
> Hide or show GUI

         text.gameObject.SetActive(true);
         btn.gameObject.SetActive(false);

> Keep live to GUI in Unity life cycle

         DontDestroyOnLoad(this);

> Time count

       timeLabel.SetActive(true);
            timeCount -= Time.deltaTime;
            // if (Mathf.Approximately(timeCount,Mathf.Epsilon))
            if (timeCount < Mathf.Epsilon)
            {
                SceneManager.LoadScene("main");
            }
            timeLabel.text = string.Format("{0:N0}", timeCount);

### GazeInteraction.cs
   
> VR gaze control

    if (gazedAt)
        {
            timer += Time.deltaTime;

            if (timer >= gazeTime)
            {
                // execute pointerdown handler
                ExecuteEvents.Execute(gameObject, new PointerEventData(EventSystem.current), ExecuteEvents.pointerDownHandler);
                timer = 0f;
            }
            if (SceneManager.GetActiveScene().buildIndex == 0&&start ==1)
            {
                text.GetComponent<Text>().text = "게임을 진행해주세요";
            }
        }