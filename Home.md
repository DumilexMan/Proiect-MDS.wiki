<h1>Proiect Metode de Dezvoltare Software</h1>

<h2>Cuprins</h2>
<li>
<a href="#Descriere proiect"> Descriere proiect </a>
</li>
<li>
<a href="#User stories">User stories</a>
</li>
<li>
<a href="#Features">Features</a>
</li>
<li>
<a href="#Diagrame">Diagrame</a>
</li>
<li>
<a href="#Descriere cod">Descriere cod</a>
</li>
<ul>
<li>
<a href="#Exemple">Exemple</a>
</li>
<li>
<a href="#Refactoring">Refactoring</a>
</li>
<li>
<a href="#Code standards">Code standards</a>
</li>
</ul>
<li>
<a href="#Source control">Source control</a>
</li>
<li>
<a href="#AI">Folosirea unui A.I. pentru asistență - ChatGPT</a>
</li>
<li>
<a href="#Issues">Issues</a>
</li>
<li>
<a href="#Teste automate">Teste automate</a>
</li>




<h2 id="Descriere_proiect">Descrierea proiectului</h2>

<h3>Proiectul consta într-o aplicație web pentru licitații și vânzări.</h3>
<h3>Platforma va permite să cumpărați produse într-un mod convenabil.</h3>

<p>Puteți încărca informații complete despre produsele pe care doriți să le vindeți, inclusiv imagini, descrieri și specificații. Aveți posibilitatea să stabiliți prețul de pornire și durata licitației pentru a atrage cumpărători interesați și a obține cel mai bun preț pentru produsul dumneavoastră. Modificarea informațiilor despre produse sau licitații este ușoară prin intermediul panoului de control al contului.
</p>
<p>Dacă sunteți în căutarea unui produs specific, puteți utiliza funcționalitatea noastră de căutare și filtrare avansată. Puteți căuta și filtra produsele disponibile în funcție de categorie, preț,data publicata astfel încât să găsiți exact ceea ce căutați.
</p>
<p>Pe lângă licitații, platforma noastră vă permite să vindeți și să cumpărați produse la preț fix. Puteți stabili prețul dorit pentru produsele dumneavoastră și cumpărătorii interesați vă pot contacta direct prin intermediul platformei pentru a discuta detalii și a finaliza tranzacția.
</p>
<p>Gestionarea contului și a informațiilor despre produsele dumneavoastră este ușoară și intuitivă. Puteți accesa și actualiza informațiile dvs. în orice moment, pentru a vă optimiza timpul și a avea o experiență plăcută de utilizare.
</p>
<p>Pentru întrebări sau neclarități, platforma noastră oferă o pagină de întrebări la care alți utilizatori pot răspunde, oferindu-vă suport.
</p>

<h2 id="User stories">User stories</h2>

<ul>
<li>Ca un utilizator care vrea să vândă un produs prin licitație, doresc să pot încărca informații despre produsul meu, să stabilesc prețul de pornire și durata licitației, astfel încât să pot atrage cumpărători interesați și să obțin cel mai bun preț pentru produsul meu.
</li>
<li>Ca un utilizator pot sa  modific datele produselor si licitatiilor mele. 
</li>
<li>Ca un cumpărător care caută un produs specific, doresc să pot căuta și filtra produsele disponibile în funcție de diferite criterii, cum ar fi categorie, preț și starea produsului, pentru a găsi exact ceea ce caut.
</li>
<li>Ca un utilizator care vrea să cumpere un produs prin anunț propriu-zis, doresc să pot să încarc informații despre produsul meu, să stabilesc prețul și să îl promovez în cadrul site-ului, astfel încât să îl fac cât mai vizibil pentru potențialii cumpărători.
</li>
<li>Ca un cumpărător interesat de un produs care este deja disponibil prin anunț propriu-zis, doresc să pot să contactez vânzătorul direct prin intermediul site-ului pentru a discuta detalii despre produs, a negocia prețul și a face tranzacția.
</li>
<li>Utilizatorul aplicatiei poate fi atat vanzator cat si cumparator. Ca si cumparator acesta poate vinde produse direct la un pret fix, ales de acesta, dar poate si sa scoata produse la licitatie, la un pret de start fixat de acesta. Pretul de vanzare final al produsului scos la licitatie poate fi mai mare datorita ofertelor cumparatorilor.
</li>
<li>Ca un utilizator care vinde sau cumpără produse frecvent, doresc să pot să îmi gestionez contul și informațiile despre produsele mele într-un mod ușor și intuitiv, astfel încât să îmi optimizez timpul și să am o experiență de utilizare plăcută.
</li>
<li>Ca un utilizator care are nevoie de ajutor sau are întrebări, doresc să am acces la o pagina de intrebari la care-mi pot raspunde alti utilizatori care ma pot ajuta in legatura cu utilizarea paginii.
</li>
<li>Ca un utilizator pot avea acces la tranzactiile la care am avut parte si pot oferi un feedback utilizatorilor cu care am avut contact din perspectiva de cumparator sau vanzator.
</li>
<li>Ca un utilizator pot avea acces la toate feedback-urile altor utilizatori din perspectiva de vanzator sau comparator pentru a ne asigura de calitatea utilizatorului
</li>
<li>Ca un utilizator nu vreau ca alti utilizatori să își poată licita la proprile licitații pentru a crește prețul.
</li>
</ul>


<h2 id="Features">Features</h2>

<ul>
<li>Utilizatorul va putea vizualiza atat anunturi verificate cat si neverificate, iar decizia de a cumpara va fi a sa. Un admin va certifica eventuala autenticitate a produsului.
</li>
<li>Utilizatorului ii vor aparea la sectiunea de recomandate,produse si licitatii care corespund tiparului tranzactiilor anterioare pe care le-a efectuat acesta.
</li>
<li>Utilizatorul nu va putea adauga produse ce s-ar putea vinde doar in mod illegal.
</li>
<li>In momentul cand s-a incheiat o tranzactie cumparatorul si vanzatorul vor primi un email in legatura cu acest lucru.
</li>
<li>Daca un utilizator primeste doar review-uri dezamagitoare in legatura cu calitatea sa de cumparator sau de vanzator acesta sa nu mai aiba drepturi la achizitii.
</li>
</ul>

<h2 id="Diagrame">Diagrame</h2>

<p>Diagrama conceptuală</p>

![diag_concept (1)](https://github.com/DumilexMan/Proiect-MDS/assets/93475691/350a77b0-2967-4d66-86ef-94b9581f1a4a)

<p>Diagrama WorkFlow</p>

![image](https://github.com/DumilexMan/Proiect-MDS/assets/93475691/fac3e465-04f8-4a69-beda-a4a96110f058)



<h2 id="Descriere cod">Descriere cod</h2>
<ul>
<li>
<h3 id="Exemple">Exemple</h3>
</li>

<ul>
<li>
Trimitere mesaje
</li>
<ul>
<li>
Informații: Pagină de pe care se trimit mesaje altor utilizatori.
</li>
<li>
Descriere comportament: Pagina va avea 2 câmpuri de completat: Destinatar și Mesaj. Căsuța destinatar primește numele unui utilizator iar căsuța mesaj primește mesajul către acesta. Această pagină poate fi folosită și în combinație cu pagina de anunțuri, completând automat câmpul pentru numele utilizatorului.
</li>
</ul>
<div style="width: 500px; height: 300px; border: 1px solid black;">
  <div style="width: 50%; height: 100%; float: left; border-right: 1px solid black;">
    <h3>HTML</h3>
    <pre>
      &lt;link rel="stylesheet" href="static/css/send_message.css"&gt;
      &lt;div id="casuta_prime"&gt;
        &lt;h1&gt;Trimite mesaj&lt;/h1&gt;
        &lt;form action="" method="post"&gt;
          &lt;input type="message_text" name="receiver_name" value="{% if nume %}{{ nume }}{% else %}receiver_name{% endif %}"&gt;
          &lt;br&gt;&lt;br&gt;
          &lt;textarea name="message_text" rows="5"&gt;&lt;/textarea&gt;&lt;br&gt;&lt;br&gt;
          &lt;input type="submit" class="custom-button" value="Trimite"&gt;
        &lt;/form&gt;
      &lt;/div&gt;
    </pre>
  </div>
  <div style="width: 50%; height: 100%; float: right;">
    <h3>PYTHON</h3>
    <pre>
@app.route('/send_message', methods=['GET', 'POST'])
@login_required
def send_message():
    # Parse request data
    if request.method == 'POST':
        sender_id = current_user.id_user
        receiver_name = request.form['receiver_name']
        receiver_id = User.query.filter_by(username=receiver_name).first()
        if receiver_id is None:
            flash('Nume gresit')
            return redirect(url_for('send_message'))

        receiver_id = receiver_id.id_user
        message_text = request.form['message_text']
        message_text = encrypt(message_text)
        # Validate request data
        if not receiver_id or not message_text:
            return 'Toate câmpurile sunt obligatorii!', 400

        # Create a new message
        new_message = Message(sender_id=sender_id,
                              receiver_id=receiver_id,
                              message_text=message_text)

        # Add message to database
        db.session.add(new_message)
        db.session.commit()

        # Return success message
        flash('Mesajul a fost trimis cu succes!', 'success')
        return redirect(url_for('send_message'))

    else:
        return render_template('send_message.html')
</pre>

<li>
Pagina de login
</li>
<ul>
<li>
Informații: Pagina folosită pentru a loga un utilizator.
</li>
<li>
Descriere comportament: Chiar dacă este folosită în mod uzual doar pentru logare, această pagină este de multe ori utilă fiind ruta pe care o trimite site-ul dacă un utilizator nelogat încearcă să acceseze ceva ce necesită să fii logat.
</li>
</ul>
<div style="width: 500px; height: 300px; border: 1px solid black;">
  <div style="width: 50%; height: 100%; float: left; border-right: 1px solid black;">
    <h3>HTML</h3>
    
![image](https://github.com/DumilexMan/Proiect-MDS/assets/93475691/1e3a0408-fe4d-47e4-ac68-b2c65decbeec)


  </div>
  <div style="width: 50%; height: 100%; float: right;">
    <h3>PYTHON</h3>
    <pre>
@app.route('/send_message', methods=['GET', 'POST'])
@login_required
def send_message():
    # Parse request data
    if request.method == 'POST':
        sender_id = current_user.id_user
        receiver_name = request.form['receiver_name']
        receiver_id = User.query.filter_by(username=receiver_name).first()
        if receiver_id is None:
            flash('Nume gresit')
            return redirect(url_for('send_message'))

        receiver_id = receiver_id.id_user
        message_text = request.form['message_text']
        message_text = encrypt(message_text)
        # Validate request data
        if not receiver_id or not message_text:
            return 'Toate câmpurile sunt obligatorii!', 400

        # Create a new message
        new_message = Message(sender_id=sender_id,
                              receiver_id=receiver_id,
                              message_text=message_text)

        # Add message to database
        db.session.add(new_message)
        db.session.commit()

        # Return success message
        flash('Mesajul a fost trimis cu succes!', 'success')
        return redirect(url_for('send_message'))

    else:
        return render_template('send_message.html')
</pre>
</ul>

<li>
<h3 id="Refactoring">Refactoring</h3>
</li>
<p>Pe parcursul proiectului codul a fost mereu refactorizat, îmbunătățind vizibilitatea și modularitatea lui.</p>
<a href="https://github.com/DumilexMan/Proiect-MDS/commit/2402849beaa4c3a59f1ba224a8fe9d804776edaf">Exemple</a>
<li>
<h3 id="Code standards">Code standards</h3>
</li>
<p>În timpul scrierii codului am avut grijă să:</p>
<ul>
<li>
Tratăm excepții:
<ul>
<li>
<pre>
try:
    vanzator = User.query.filter_by(id_user=tranzactie.seller_id).first()
    cumparator = User.query.filter_by(id_user=tranzactie.buyer_id).first()
except AttributeError:
    flash('Cale gresita!', 'warning')
    return render_template('transactions.html')
</pre>
</li>

</ul>
</li>

<li>
Restricționăm accesul neautorizat
<ul>
<li>
@login_required
</li>
</ul>
</li>
</ul>


<h2 id="Source control">Source control</h2>
<h3>Branches</h3>
<p><a href="https://github.com/MirceaPetcu/Proiect-MDS/branches/active">https://github.com/MirceaPetcu/Proiect-MDS/branches/active<a/>
</p>
<p><a href="https://github.com/DumilexMan/Proiect-MDS/branches">https://github.com/DumilexMan/Proiect-MDS/branches</a>
</p>



<ul>
<li>
In branch-ul Adam am dezvoltat pagina de intrebari si raspunsuri,posibilitatea de a oferi un feedback unei tranzactii din perspectiva de cumparator si vanzator.
</li>
<li>
branch licitatie - adaugarea optiunii de a face licitatii pe langa posibilitatea de a post anunturi clasice
</li>
<li>
branch buy-problem - rezolvarea bug-ului de functionalitate: cumparatorului nu i se trecea in proprietate bunul cumparat de la vanzator, respectiv vanzatorului ii ramanea produsul
</li>
<li>
branch dashboard - adaugarea unui dashboard pentru gestionarea informatiilor contului utilizatorului
</li>
<li>
branch refactor-optim - optimizarea functionalitatilor proiectului, tratarea de exceptii, rezolvarea problemelor de legate de inchiderea anunturilor/licitatiilor
</li>
<li>
branch frontend-mircea - adaugarea de frontend peste toate fisierele de autentificare si de datele personale ale utilizatorului
</li>
<li>
branch frontend_final - optimizarea frontendului pe anumite fisiere necorelate cu tema proiectului
</li>
</ul>

<h3>Commits</h3>
<p><a href="https://github.com/DumilexMan/Proiect-MDS/commits?author=DumilexMan">https://github.com/DumilexMan/Proiect-MDS/commits?author=DumilexMan</a>
</p>

<h2 id="AI">Folosirea unui A.I. pentru asistență - ChatGPT</h2>

<p>În cadrul acestui proiect am folosit Inteligența Artificială (ChatGPT) pentru a ne ușura munca, aceasta având rolul de asistență.
</p>
<p>Pe parcursul proiectului Inteligența Artificială ne-a ajutat la:
</p>
<ul>
<li>Generarea de template-uri.</li>
<li>Gasirea de bug-uri.</li>
<li>Explicarea functionalităților unor functii.</li>
<li>Refactoring.</li>
<li>Completarea codului după template-uri date.</li>
</ul>

<p>De multe ori Inteligența Artificială a fost folosită pentru a mări viteza cu care era scris codul de membrii echipei, ajutând la generarea codului (copilot) sau la depanarea acestuia (reviewer).</p>

![image](https://github.com/DumilexMan/Proiect-MDS/assets/93475691/135f58bf-2044-44bf-b50a-a9b68993a346)

<p>Templateurile generate de Inteligența Artificială au fost de mare ajutor deoarece au scăzut timpul care trebuia să fie dedicat cercetării modului de utilizare al tehnologiei disponibile.</p>

![image](https://github.com/DumilexMan/Proiect-MDS/assets/93475691/472be1df-0a86-443b-b193-7b15a8af1514)


<p>Depanarea codului a fost extrem de utilă deoarece Inteligența Artificială nu era capabilă doar să descopere probleme legate de scrierea greșită a codului, dar și probleme legate de logica din spatele codului.</p>

![image](https://github.com/DumilexMan/Proiect-MDS/assets/93475691/0fc8368a-7a04-46d4-b9dd-d628c80e604a)


<h2 id="Issues">Issues</h2>

<p>Pentru a rezolva bug-uri depistate am creat mai multe issues și branch-uri.</p>

<a href="https://github.com/DumilexMan/Proiect-MDS/pulse">Issues/Branches</a>

<h2 id="Teste automate">Teste automate</h2>

<p>Pentru a testa funcționalitatea programului am creat teste automate.</p>

<ul>
<li>
test_add_user_product_post.py
<ul>
<li>
<pre>
import unittest
from datetime import datetime

from flask import Flask
from werkzeug.security import generate_password_hash

from app import app, LoginForm, bcrypt
from models import db, User, Product, Post
from flask_testing import TestCase
from flask_login import current_user



class ModelsTestCase(unittest.TestCase):
    def setUp(self):
        app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///:memory:'
        app.config['TESTING'] = True
        self.app = app.test_client()
        db.create_all()

    def tearDown(self):
        db.session.remove()
        db.drop_all()

    def test_user_model(self):
        user = User(
            email='test@example.com',
            password='password',
            username='testuser',
            name='Test User',
            address='Test Address',
            role='user',
            last_active=datetime.utcnow()
        )

        db.session.add(user)
        db.session.commit()

        retrieved_user = User.query.filter_by(username='testuser').first()
        self.assertIsNotNone(retrieved_user)
        self.assertEqual(retrieved_user.email, 'test@example.com')
        self.assertEqual(retrieved_user.name, 'Test User')
        self.assertEqual(retrieved_user.address, 'Test Address')
        self.assertEqual(retrieved_user.role, 'user')
        self.assertIsNotNone(retrieved_user.last_active)

    def test_product_model(self):
        product = Product(
            name='Test Product',
            price=10.99,
            category='Test Category',
            id_user=1
        )

        db.session.add(product)
        db.session.commit()

        retrieved_product = Product.query.filter_by(name='Test Product').first()
        self.assertIsNotNone(retrieved_product)
        self.assertEqual(retrieved_product.price, 10.99)
        self.assertEqual(retrieved_product.category, 'Test Category')
        self.assertEqual(retrieved_product.id_user, 1)

    def test_post_model(self):
        post = Post(
            title='Test Post',
            description='Test Description',
            id_user=1,
            price=9.99,
            start_date=datetime.utcnow(),
            end_date=datetime.utcnow(),
            id_product=1,
            status='active'
        )

        db.session.add(post)
        db.session.commit()

        retrieved_post = Post.query.filter_by(title='Test Post').first()
        self.assertIsNotNone(retrieved_post)
        self.assertEqual(retrieved_post.description, 'Test Description')
        self.assertEqual(retrieved_post.id_user, 1)
        self.assertEqual(retrieved_post.price, 9.99)
        self.assertIsNotNone(retrieved_post.start_date)
        self.assertIsNotNone(retrieved_post.end_date)
        self.assertEqual(retrieved_post.id_product, 1)
        self.assertEqual(retrieved_post.status, 'active')


if __name__ == '__main__':
    unittest.main()
</pre>
</li>
</ul>
</li>
<li>
test_route.py
</li>
<ul>
<li>
<pre>
import unittest
from datetime import datetime

from flask import Flask
from werkzeug.security import generate_password_hash

from app import app, LoginForm, bcrypt
from models import db, User, Product, Post
from flask_testing import TestCase
from flask_login import current_user


class AppTestCase(unittest.TestCase):
    def setUp(self):
        self.app = app.test_client()

    def test_home_route(self):
        response = self.app.get('/')
        self.assertEqual(response.status_code, 200)


if __name__ == '__main__':
    unittest.main()
</pre>
</li>
</ul>
</ul>

<p>
Rezultate
</p>

![image](https://github.com/DumilexMan/Proiect-MDS/assets/93475691/f896f2f3-5ea5-4a4a-ad00-002e5dbb91a9)

![image](https://github.com/DumilexMan/Proiect-MDS/assets/93475691/54919be5-0ffe-407c-9aa7-9179f044c361)

![image](https://github.com/DumilexMan/Proiect-MDS/assets/93475691/51416ef6-76da-479e-b8c6-ec1dc1a5d9c5)


