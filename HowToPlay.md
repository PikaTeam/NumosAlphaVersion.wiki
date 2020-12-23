<p align="center">
  <img src="https://user-images.githubusercontent.com/50797734/100894383-1c201b80-34c5-11eb-9ba9-38145b8695bc.png">
</p>
<div dir='rtl' lang='he'>

## איך משחקים?
#### תזוזה
כמו שכבר ראיתם משחק המחשב נראה אחרי העלאה באופן הבא:
<img width="1481" alt="55" src="https://user-images.githubusercontent.com/50797734/102951887-8fbab480-44d6-11eb-9167-32173cad015c.PNG">
על מנת שהדמות תזוז על השחקן ללחוץ על מקשי החצים (ימינה, שמאלה, למעלה, למטה).
הסקריפט שאחראי על הפעולות הללו נקרא (Player2DControler) והקוד שבזכותו הדמות נעה לכל הכיווינים הינו:

      //left movment limit -66.55
        if (Input.GetKey(KeyCode.LeftArrow))
        {
            double LeftLimitWall = -66.55;
            Vector3 move = transform.position + Vector3.left * Time.deltaTime * speed;
            if (transform.position.x > LeftLimitWall || move.x > LeftLimitWall)
                return transform.position + Vector3.left * Time.deltaTime * speed;
            else
                return transform.position;
        }

        //right movment limit 130.45
        else if (Input.GetKey(KeyCode.RightArrow))
        {
            double LimitRightWall = 130.45;
            Vector3 move = transform.position + Vector3.right * Time.deltaTime * speed;
            if (transform.position.x < LimitRightWall || move.x < LimitRightWall)
                return transform.position + Vector3.right * Time.deltaTime * speed;
            else
                return transform.position;
        }

        //down movment limit -5.3
        else if (Input.GetKey(KeyCode.DownArrow))
        {
            double LimitBottom = -5.3;
            Vector3 move = transform.position + Vector3.down * Time.deltaTime * speed;
            if (transform.position.y > LimitBottom || move.y > LimitBottom)
                return transform.position + Vector3.down * Time.deltaTime * speed;
            else
                return transform.position;
        }

        //up (not included jump function) movment limit -3.36
        else if (Input.GetKey(KeyCode.UpArrow))
        {
            double LimitTop = -3.36;
            Vector3 move = transform.position + Vector3.up * Time.deltaTime * speed;
            if (transform.position.y < LimitTop || move.y < LimitTop)
                return transform.position + Vector3.up * Time.deltaTime * speed;


כאשר את ה-speed הגדרנו מבעוד מועד.
כעת כפי שאפשר לראות בקוד ישנם גבולות שהגבולות הללו הם האזורים אותם הדמות לא יכולה לעבור במפה, פירושו שאם הדמות תגיע לאזורי האיקס או הואי שמייצגים את הגבולות היא תיתחם ולא תוכל לעבור אותם.
<img width="1480" alt="56" src="https://user-images.githubusercontent.com/50797734/102952121-1374a100-44d7-11eb-872e-1b86fa6cc5e6.PNG">
 פרט לגבולות הללו ישנם אזורים אליהם הדמות יכולה להיכנס, כמו למשל המאפייה המוצגת מעל, על מנת להיכנס למאפיה על השחקן ללחוץ במקלדת על התו "h".
בעת הכניסה למאפיה השחקן לא יוצג (זאת בשל תקלה טכנית שבעקבותיה הגבולות מסך נתחמים ולא מציגים את התמונה המלאה שאנו רואים אצלנו ביוניטי) אל אך חשש ואל דאגה, לחצו על מקש ימינה לחיצה ארוכה והוא יופיע.
<img width="1474" alt="57" src="https://user-images.githubusercontent.com/50797734/102952225-5d5d8700-44d7-11eb-950e-fba7f803922a.PNG">
על מנת לצאת מהמאפייה או כל מקום אחר אליו אתם נכנסים (פרט לאזור הטאבון שמה יוצאים על ידי עמידה ליד האוהל ולחיצה על כפתור ה-h( יש ללכת שמאלה עד לקצה המפה.
הקוד שאחראי על החלק הזה הינו הקוד הבא:
       
//H key down -> getting into places


        else if (Input.GetKeyDown(KeyCode.H) || Input.GetKey("h"))

        {
            double rightEnternceLaFarmaBaginDistance = -15.55;
            double leftEnternceLfarmaEndDistance = -13.55;
            Vector3 move = transform.position + Vector3.down;
            if (transform.position.x < leftEnternceLfarmaEndDistance && transform.position.x > rightEnternceLaFarmaBaginDistance)
            {
                SceneManager.LoadScene("LaFarma");
                return transform.position; //ToDo Pass into ohter secne
                //Debug.Log("we are the chmpions");
            }

            double rightEnternceGuessTasteaBaginDistance = 54.45;
            double leftEnternceGuessTasteEndDistance = 58.45;
            if (transform.position.x > rightEnternceGuessTasteaBaginDistance && transform.position.x < leftEnternceGuessTasteEndDistance)
            {
                SceneManager.LoadScene("GuessTaste");
                return transform.position;
                //return transform.position + move; //ToDo Pass into ohter secne
            }

            //right now the shop is not ready yet so it sends you temporary to la farma
            double PlusShopLimitEnternce = 114.45;
            if (transform.position.x > PlusShopLimitEnternce)
            {
                SceneManager.LoadScene("LaFarma");
                return transform.position;
                //return transform.position + move; //ToDo Pass into ohter secne
            }

            else
                return transform.position;
        
       
        }

במידה וחשקה נפשכם לבקר באזור של המאפייה ולהתרשם מחלק המשימה בה, עליכם ללכת אל המאפיה, ללחוץ על מקש ה-H בכניסה לאוהל ובתוך האוהל ללחוץ על כפתור ה-a (זאת משום שבעתיד יופיעו אפשרויות בחירה מתוכן יוכל השחקן לבחור אחת ובהתאם לאות שנלחצה יתבע הליך מסוים).
<img width="1522" alt="58" src="https://user-images.githubusercontent.com/50797734/102952443-d78e0b80-44d7-11eb-9d1b-ec0060044b79.PNG">
על מנת לצאת מהאזור של המשימה על השחקן נכון לכרגע לגשת אל הכניסה לאוהל וללחוץ על H.
הקוד השולט במעברים הללו נמצא בתוך הסקריפט "MovmentInGustus" והקוד אשר מפעיל את העניין הוא:


else if (Input.GetKeyDown(KeyCode.A) || Input.GetKey("a"))
        {
                SceneManager.LoadScene("GuessTasteTabon");
                return transform.position; //ToDo Pass into ohter secne
            }

            else
            {
                return transform.position;
            }
        }


(פרט לקוד הנל יש גם את הקוד שדואג להליכה ,במקרה הזה הגבולות שונים בגלל שגודל הדמויות והתצוגה ישתנו בהתאם).

#### לכידת מומיות
כולכם וודאי כבר ראיתם את אחת המומיות השליליות שלנו
<img width="1481" alt="55" src="https://user-images.githubusercontent.com/50797734/102951887-8fbab480-44d6-11eb-9167-32173cad015c.PNG">
על מנת ללכוד מומיה שלילית ולקבל בעתיד נקודות ומטבעות עליכם להשליך עליה גליל חניטה, את גליל החניטה ניתן להלשיך על המומיה באמצעות לחיצה על מקש ה-b במקלדת, 
על מנת לוודא שהגליל יפגע בדמות ויפעיל טריגר מסוים הלבשנו על שלוש הדמויות המעורבות את ה-collider box 2d ועל הדמות של המומיה הלבשות גם את ה-rigidoby 2d
כמו כן יצרנו כמה סקריפים: BandgaeHit סקריפט שבאמצעותו אנו מפעילים את הקווסט
<img width="1486" alt="59" src="https://user-images.githubusercontent.com/50797734/102952811-a9f59200-44d8-11eb-8e1e-4b3960849875.PNG">
על מנת לפתוח את הקווסט אנו נעזרים בפקודה:



    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.gameObject.tag=="Mummy")
        {
            Instantiate(QuestPad);
        }
    }


ואנו משתמשים גם בקוד ThrowBandget שאותו מלבישים על השחקן הראשי וזה הקוד שבאמצעותו בעצם אנו זורקים את הגליל חניטה על המומיה
הקוד הינו:


    public GameObject Bandge;
    public float Speed = 0.3f;
    
    public void Update()
    {



         if (Input.GetKeyDown(KeyCode.B))
        {
            GameObject Band = Instantiate(Bandge,transform.position,new Quaternion());
            Band.GetComponent<Rigidbody2D>().velocity = Vector2.right * Speed;

        }
    }

המומיות עצמם במצב אידאלי אמורות לרדוף אחרי השחקן תוך מימוש אלגוריתם A STAR, במקרה שלנו אנחנו הצלחנו לממש אותו אבל ה-itch לא הצליח לקמפל את הפקאג' שבאמצעותו הצלחנו לממש את הבדיקת שיוויון, על כן בהצגת הבטא שלנו המומיות הינן זזות, בעוד בפרויקט היוניטי עצמו הן כן זזות כהלכה ועוקבות אחרי השחקן כנדרש.
על מנת לגרום למומיות לרדוף אחרי השחקן אנו יצרנו גרף וצירפנו לגרף שני סקריפטים עיקריים והם: ASTAR שערכנו אותו בהתאם למערכת ה-2.5 מימד שלנו.<br/>
TargetMover <br/>
BoundedAreaGraph<br/>
Chaser שהיה אחראי על תזוזת המומיות שלנו אחרי המספר אפס.
אחד החלקים העיקריים בקוד שלנו (כי הוא ארוך ונתייחס כרגע לתכלס) הוא הבדיקה האם node הבא שווה ערך ל-node הרצוי, מבחינת דיבאג התוצאה הייתה זהה, אך מבחינת היוינטי ההשוואה של האיקוולס הייתה הרבה הרבה יותר מדי מדויקת עד לכדי חישוב שלא יכולנו להגיע אליו (ממש על קשקש הכמה מספרים אחרי האפס שאותם מוסיף בדרך כלל היוניטי בכוחות עצמו) על כן על מנת לפתור את הבעיה הזו נעזרו ב-miscutil שיבאנו בעקיפין ליוניטי, מה שאפשר לנו להשתמש באופרטור ההשוואה "==" במקום ב"equals", כפי שניתן לראות מודגש בקוד מטה



public class AStar
    {
        public static List<NodeType> GetPath<NodeType>(IWeightedGraph<NodeType> graph, NodeType startNode, NodeType endNode, Func<NodeType, NodeType, float> heuristic, int maxiterations = 10000)
        {
            List<NodeType> path = new List<NodeType>();
            FindPath(graph, startNode, endNode, path, heuristic, maxiterations);
            return path;
        }

        public static void FindPath<NodeType>(
            IWeightedGraph<NodeType> graph,
            NodeType startNode,
            NodeType endNode,
            List<NodeType> outputPath,
            Func<NodeType, NodeType, float> heuristic,
            int maxiterations = 10000)
        {
            HashSet<EnrichedNode<NodeType>> exploredNodes = new HashSet<EnrichedNode<NodeType>>(); // closed list
            SimplePriorityQueue<EnrichedNode<NodeType>> scannedNodes = new SimplePriorityQueue<EnrichedNode<NodeType>>(); // open list
            
            // add startNode to the scannedNodes
            var enrichedStartNode = new EnrichedNode<NodeType>(startNode, 0, heuristic(startNode, endNode));
            scannedNodes.Enqueue(
                enrichedStartNode,
                enrichedStartNode.fScore);

            int i = 0;

            while (scannedNodes.Count > 0 && i++ < maxiterations) // while there are still scanned nodes that we need to explore.
            {
                // get best scanned node (respective to f(n)
                var currentNode = scannedNodes.Dequeue();

                // if its the endNode then we are done.
                if (Operator.Equal<NodeType>(currentNode.node,endNode))
                {
                    PathBackTracking(currentNode, outputPath);
                    return;
                }

                // scan its neighbors.
                foreach (var nodeInScan in graph.Neighbors(currentNode.node))
                {
                    var enrichedNodeInScan = new EnrichedNode<NodeType>(nodeInScan.Key);
                    if (scannedNodes.Contains(enrichedNodeInScan)) // already scanned
                    {
                        var fullyEnrichedNodeInScan = scannedNodes.Select(n => n)
                                                                  .Where(n => n == enrichedNodeInScan)
                                                                  .First();
                        if (fullyEnrichedNodeInScan.distanceFromStart >= currentNode.distanceFromStart + nodeInScan.Value) // if found a better path to it via currentNode.
                        {
                            // update path cost in distanceFromStart
                            fullyEnrichedNodeInScan.distanceFromStart = currentNode.distanceFromStart + nodeInScan.Value;
                            // update the priority
                            scannedNodes.UpdatePriority(fullyEnrichedNodeInScan, fullyEnrichedNodeInScan.fScore);
                            // update lastUpdatedFrom
                            fullyEnrichedNodeInScan.lastUpdatedFrom = currentNode;
                        }
                        else continue;
                    }    
                    else if (exploredNodes.Contains(enrichedNodeInScan))
                    {
                        var fullyEnrichedNodeInScan = exploredNodes.Select(n => n)
                                                                   .Where(n => n == enrichedNodeInScan)
                                                                   .First();
                        if (fullyEnrichedNodeInScan.distanceFromStart >= currentNode.distanceFromStart + nodeInScan.Value) // if found a better path to it via currentNode.
                        {
                            // update path cost in distanceFromStart
                            fullyEnrichedNodeInScan.distanceFromStart = currentNode.distanceFromStart + nodeInScan.Value;
                            // update lastUpdatedFrom
                            fullyEnrichedNodeInScan.lastUpdatedFrom = currentNode;
                            // put it back to the scannedNodes. and remove it from explored.
                            scannedNodes.Enqueue(fullyEnrichedNodeInScan, fullyEnrichedNodeInScan.fScore);
                            exploredNodes.Remove(fullyEnrichedNodeInScan);
                        }
                        else continue;
                    }
                    else
                    {
                        var fullyEnrichedNodeInScan = new EnrichedNode<NodeType>(
                                nodeInScan.Key,
                                currentNode.distanceFromStart + nodeInScan.Value,
                                heuristic(nodeInScan.Key, endNode),
                                currentNode
                            );
                        scannedNodes.Enqueue(fullyEnrichedNodeInScan, fullyEnrichedNodeInScan.fScore);
                    }

                }

                exploredNodes.Add(currentNode);
            }



        }

        private static void PathBackTracking<NodeType>(EnrichedNode<NodeType> endNode, List<NodeType> outputPath)
        {
            var currentNode = endNode;
            while (currentNode != null)
            {
                outputPath.Add(currentNode.node);
                currentNode = currentNode.lastUpdatedFrom;
            }

            outputPath.Reverse();
        }



        // Node enriched with additional information
        private class EnrichedNode<NodeType> : IEquatable<EnrichedNode<NodeType>>
        {
            public EnrichedNode(NodeType node, float distanceFromStart = -1, float heuristiceDistance = -1, EnrichedNode<NodeType> lastUpdatedFrom = null)
            {
                this.node = node;
                this.distanceFromStart = distanceFromStart;
                this.lastUpdatedFrom = lastUpdatedFrom;
                this.heuristiceDistance = heuristiceDistance;
            }


            public NodeType node { get; } // Note: readonly, this is the ID of EnrichedNode.
            public float distanceFromStart { get; set; } // g(x)
            public EnrichedNode<NodeType> lastUpdatedFrom { get; set; } // parent
            public float heuristiceDistance { get; } // h(x)
            public float fScore { get { return distanceFromStart + heuristiceDistance; } }

            public bool Equals(EnrichedNode<NodeType> other)
            {
                return (!object.ReferenceEquals(other, null) && node.Equals(other.node));
            }

            public override bool Equals(object other)
            {
                if (other == null || other.GetType() != this.GetType())
                    return false;

                var otherNode = other as EnrichedNode<NodeType>;

                return this.Equals(other);
            }

            public override int GetHashCode()
            {
                return node.GetHashCode();
            }

            public static bool operator ==(EnrichedNode<NodeType> node1, EnrichedNode<NodeType> node2)
            {
                if (object.ReferenceEquals(node1, null) && object.ReferenceEquals(node2, null))
                    return true;

                return !object.ReferenceEquals(node1, null) && node1.Equals(node2);
            }
            public static bool operator !=(EnrichedNode<NodeType> node1, EnrichedNode<NodeType> node2)
            {
                return !(node1 == node2);
            }
        }



אחרי שסידרנו את הדבר המוצג למעלה אצלנו ביוניטי הצלחנחו ליצור מצב שבו המומיה הלכה אחרי השחקן כפי שרצינו:
<img width="1153" alt="60" src="https://user-images.githubusercontent.com/50797734/102953720-9fd49300-44da-11eb-8f08-bb42bccc7563.PNG">
<img width="1201" alt="61" src="https://user-images.githubusercontent.com/50797734/102953718-9f3bfc80-44da-11eb-8f06-6b88799b5b13.PNG">


</div>