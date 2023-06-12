Lorsque l'on lance recalibrating_lear_flexible.py du github brut:
On obtient les prédictions du prix de l'electricité pour les 24h de chaque jours entre début 2015 et fin 2016

Voir si on peut ajouter des lignes à un fit pout df_train (pour ne pas avoir à refaire un fit sur la totalité des données à chaque prédiction): Utiliser un modèle de machine learning existant et le feeder avec des nouivelles data

06/01/23 !!!! Faire un ETL qui récupère les données nécessaires et les mettre à jour 

12/03/2023 : 
- Avoir une approche économique ? quel gain est à prévoir pour une amélioration de l'erreur de 0.1% ? Pour quelle baseload (En W)?
- Ajouter une étape "mise en production du modèle" pour la livraison 
- Ajouter un interval de confiance aux prédicttions
- 

02/06/2023:
- indiquer un intervalle de confiance pour nos prédictions.
- Regarder si les prédictions sont meilleures la journée (lorsqu'il y a du soleil) / lorsqu'il y a du vent

11/06/2023 : 
- Mettre le meilleur modèle dans un environnemnt de production
Etapes:
1. Prepare your Codebase:

Ensure that your codebase is well-structured, modular, and follows best practices.
Make sure you have a clear separation between training and deployment code.

2. Set up an AWS Account:

If you don't already have an AWS account, sign up for one at https://aws.amazon.com/.
Familiarize yourself with the AWS Management Console.

3. Create an S3 Bucket:

Amazon Simple Storage Service (S3) is an object storage service that you can use to store your model files and data.
Create an S3 bucket using the AWS Management Console or AWS CLI (Command Line Interface) to store your model artifacts, training data, and any other necessary files.

4. Choose an EC2 Instance Type:

Amazon Elastic Compute Cloud (EC2) provides resizable compute capacity in the cloud.
Choose an EC2 instance type that suits your model's requirements (e.g., CPU or GPU instances).

5. Launch an EC2 Instance:

Launch an EC2 instance using the chosen instance type.
Ensure that you configure security groups and networking settings appropriately.

6. Install Dependencies and Frameworks:

Connect to your EC2 instance and install the required dependencies and frameworks for your model.
For Python-based models, you can use pip or conda to install libraries such as TensorFlow, PyTorch, or scikit-learn.

7. Clone your GitHub Repository:

Clone your GitHub repository onto the EC2 instance to access your codebase.
Ensure that you have the necessary access credentials to pull the code.

8. Configure Training and Deployment Scripts:

Update your codebase to include separate scripts for training and deployment.
The training script should load the latest data, train the model, and save the updated model artifacts to the S3 bucket.
The deployment script should load the trained model from the S3 bucket and expose an API endpoint for making predictions.

9. Set up AWS Data Pipeline (Optional):

If you have a scheduled pipeline for fetching new data and triggering model training, you can set up an AWS Data Pipeline.
Configure the pipeline to fetch new data, trigger the training script on the EC2 instance, and save the updated model artifacts to the S3 bucket.

10. Test and Deploy:

Test your training and deployment scripts locally on the EC2 instance to ensure they work correctly.
Once everything is tested, deploy the deployment script as a web server using a WSGI (Web Server Gateway Interface) server like Gunicorn or uWSGI.
Configure the server to automatically start on instance boot.

11. Scale and Monitor:

Based on your model's workload and traffic, monitor the performance of your EC2 instance and consider scaling it up or down as needed.
Utilize AWS CloudWatch to monitor the EC2 instance, set up alerts, and track performance metrics.


