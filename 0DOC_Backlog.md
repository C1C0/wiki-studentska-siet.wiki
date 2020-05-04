---
title: 0DOC_Backlog
author: Kristián Palovič
---

# Študentská sieť: Produktový backlog

## Obsah Produktového backlogu

- [Študentská sieť: Produktový backlog](#%c5%a0tudentsk%c3%a1-sie%c5%a5-produktov%c3%bd-backlog)
  - [Obsah Produktového backlogu](#obsah-produktov%c3%a9ho-backlogu)
  - [Použité technológie](#pou%c5%beit%c3%a9-technol%c3%b3gie)
  - [Základné funkcie](#z%c3%a1kladn%c3%a9-funkcie)
  - [Login](#login)
  - [Kalendár](#kalend%c3%a1r)
  - [Notes](#notes)
    - [Popis](#popis)
    - [Technické prevedenie](#technick%c3%a9-prevedenie)

## Použité technológie

Front-end:
- Angular 8

Back-End:
- Ruby On Rails

## Základné funkcie

- [x] LOGIN
  - [x] Login Stránka - bez tohto sa ďalej žiak nepohne
  - [x] Prvé prihlásenie
- [x] Kalendár
  - [x] rôzne farby označenia udalostí
  - [x] CRUD udalostí (okrem update)
  - [x] filtre
  - [x] zobrazenie týždňa
- [ ] Notes
  - [ ] Panel nástrojov
- [ ] Rôzne kalkulačky
  - [ ] Osloviť Photomath
  - [ ] IP-kalkulačky rôznych typov, hry
    - [ ] IPv4
    - [ ] IPv6
- [ ] Upozornenia
  - [ ] mail
  - [ ] notifikácie
- [ ] Chat / Diskusné skupiny


## Login

Účty sa neregistrujú - generujú sa automaticky systémom - prípadne administrátorom. V prvých verziách sa ráta len s ručným nahadzovaním (seedovanie pomocou railsov), vzhľadom na obmedzený počet užívateľov. Ako prihlasovacie meno bude slúžiť E-mail adresa užívateľa - Default je školská e-mail adresa. Heslo si užívateľ neskôr po prvom prihlásení bude **musieť** zmeniť. Bez toho ho systém ďalej nepustí.
Tieto prvé requesty na server su vykonané pomocou hlavičiek s týmito údajmi. Pre zabezpečenie údajov, je nutné použiť SSL (HTTPS).

Po prihlásení a zmene hesla sa hlavička hesla zmení na hlavičku "password-digest". Jedná sa o za-hash-ované heslo. Je to pre prípad, ak by niekto odchytil užívateľov request na server. Kľúč, ktorým bol digest vytvorený, má len server. Samozrejme, toto útočníka neodradí k tomu, aby sa dostal k údajom. Preto je nutné použiť HTTPS.

1. Prihlásenie pomocou mena a hesla
![login](login-1.png)
Po zadaní údajov v správnom formáte sa odošle request na API server s potrebnou hlavičkou.

| email:    | t@t.t      |
| :-------- | :--------- |
| password: | *12345678* |

Angular odošle requst pomocou tejto funkcie.
```ts
'src/app/login/login.component.ts'

  onLogIn(): void {
    this.authService
      .login(this.loginForm.value)
      .subscribe(student => {
        console.log(student);
        //sets state of app to change password
        if (student) {
          //pass new student into student: BehaviourSubject
          this.authService.student.next(student);

          //If first log in, this.initLogin = true
          this.initLogin = !student.password_changed;

          //set to LS
          this.lss.setToLS(this.lss.userData, student);
          if (!this.initLogin) {
            //nav to /home, if not init login
            this.router.navigate(['/user/home']);
          }

          //if was true before, makes sure to switch it to false
          this.invalidCredentials = false;
        }},
        error => {
          //for displaying, that invalid credentials were set
          this.invalidCredentials = true;
        }
      );
  }
```
```ts
'src/app/auth/auth.service.ts'

  //sends HTTP GET request to server
  //if all headers are valid, API sends valid student
  login(credentials: { email: string; password: string }): Observable<Student> {
    return this.http
      .get<Student>(environment.fetchUrl+ "student", {
        headers: new HttpHeaders()
          .set('email', credentials.email)
          .set('password', credentials.password),
      }).pipe(
        catchError(this.handleError)
      );

  }
```
API príjme request a pošle ho na **students_controller**. 
pomocou príkazu `before_action :<meno funkcie>` najprv skontroluje potrebné hlavičky a ich formát.

```ruby
'validate_helper.rb'

  def check_valid_header_password
    if request.headers["email"] != nil && request.headers["password"] != nil
      validStudent = Student.find_by(email: request.headers["email"])

      if validStudent.nil?
        render json: { message: "No valid user" }, status: 401
      else
      #authenticate method comes from has_secure_password. 
      #Converts string with its private key and compares it with password_digest
        if !validStudent.authenticate(request.headers["password"])
          render json: { message: "No valid password" }, status: 401
        end
      end
    else
      render json: { message: "No valid headers" }, status: 401
    end
  end
```

Ten v prípade správnych dát v hlavičkách pošle príkaz modelu Študenta, ktorý na základe e-mailovej adresy daného študenta vráti. Kontrolér následne odošle študenta späť angularu.
```ruby
'students_controller.rb'

  include ValidateHelper
  before_action :check_valid_header_password, only: [:login]

  def login
    render json: Student.find_by(email: request.headers["email"]), except: [:id, :created_at, :updated_at], status: 200
  end
```

2. Zmena hesla
![change password](login-2.png)
Funkcia zodpovedná za zmenu hesla: 
```ts
'src/app/login/chaned-pass/chaned-pass.component.ts'

  onSubmit() {
    let p1: string = this.changePassForm.get('password').value;
    let p2: string = this.changePassForm.get('checkPassword').value;

    this.authService.changePass(p1, p2)
  }
```
```ts
'src/app/auth/auth.service.ts'

changePass(p1: string, p2: string) {
    if (p1 === p2) {
      this.student.pipe(take(1)).subscribe((student) => {
        student.password_changed = true;

        console.log(student);

        this.http
          .put<Student>(
            environment.fetchUrl+'student/edit',
            {
              student:{
                password: p1,
                password_confirmation: p2,
              }
            }
          )
          .subscribe((student) => {
            console.log(student);

            //creates instance in local storage, to allow auto-login
            this.lss.setToLS(this.lss.userData, student);

            this.student.next(student);
            //to continue to next page
            this.router.navigate(['/user/home']);
          });
      });
    }
  }
```
V tomto prípade je request posladný už so spomínaným za-hash-ovaným heslom v hlavičke. Táto hlavička sa odteraz bude posielať s každým requestom na server a každý request bude spracovaný ako osobitné prihlásenie. (Odpoúčaný postup pri vytváraní RESTful servera)

O to, aby sa pre každý request nemuseli hlavičky písať osobitne, sa postará tzv. 'interceptor'. Je to service, ktorý slúži presne pre tento účel. Pridať hlavičku na každý reques podľa podmienok.

```ts
'src/app/auth/auth-interceptor.ts'

@Injectable()
export class AuthInterceptorService implements HttpInterceptor {

  intercept(req: HttpRequest<any>, next: HttpHandler) {
      //puts headers only if not login
    if (req.url !== environment.fetchUrl + 'student') {
      let student: Student = JSON.parse(localStorage.getItem('userData'))
      const modifiedRequest = req.clone({
        headers: req.headers
          .set('email', student.email)
          .set('password-digest', student.password_digest),
      });

      return next.handle(modifiedRequest);
    }else{
        return next.handle(req)
    }
  }
}
```
Na serveri request spracuje students_controller. 
```ruby
'students_controller.rb'

  include ValidateHelper
  before_action :check_valid_header_password, only: [:login]

  #used for changing users password
  def edit
    @user = Student.find_by(email: request.headers["email"])
    if @user.update(password: student_params[:password], password_confirmation: student_params[:password_confirmation])
      @user.update(password_changed: true)
      render json: @user, except: [:id, :created_at, :updated_at], status: 200
    else
      render json: { student: "password NOT changed" }, status: 400
    end
  end
```
```ruby
'validate_helper.rb'

#checks digest, not password
  def check_valid_header_password_digest
    #existence of headers
    if request.headers["email"] != nil && request.headers["password-digest"] != nil
      #find user if exists
      validStudent = Student.find_by(email: request.headers["email"])
      if validStudent.nil?
        render json: { message: "No valid user" }, status: 401
      else
        #check password-digest
        if validStudent.password_digest != request.headers["password-digest"]
          render json: { message: "No valid digest" }, status: 401
        end
      end
    else
      render json: { message: "No valid headers" }, status: 401
    end
  end
```
## Kalendár

Každý účet má svoj vlastný kalendár. Pre triedu je vygenerovaný jeden triedy. Vlastný kalendár si spravuje užívateľ/študent sám. Triedny je spravovaný povereným užívateľom alebo predsedom - prípadne podľa pravidiel aj inými žiakmi.



## Notes

### Popis

Poznámkový blok inšpirovaný službou OneNote od spoločnosti Microsoft. Poznámky budú môcť zapisovať všetci, systém ich bude zaznamenávať, no všetky zmeny odobrý až daný kontribútor (predseda triedy *(default)*, poverená osoba).

Defaultne budú notes obsahovať jednu pred-vytvorenú tutoriálovú sekciu ktorá v krátkosti ukáže, čoho sú notes schopné a ako ich používať. Študenti budú mať následne možnosť hocikedy, ľubovoľne vytvoriť a používať sekcie podľa ich vlastného úsudku. Odporúčanie je vytvoriť jednu sekciu na každý predmet (skupinu predmetov). V ďalších verziách sa maximálny počet sekcií môže zvýšiť.

V každej sekcii sa budú vytvárať tzv. stránky. Každá stránka sa môže stať sub-stránkou inej stránky až o 4 úrovne.

Vzhľadom na šetrenie internetovej prevádzky, sa vykonané zmeny pred opustením stránky budú musieť nahrať na server. V prípade Vis Major (výpadok energie/internetu) sa obsah v prvých verziách stránky stratí. Bude zabezpečené automatické nahrávanie, avšak len každých 5 minút.

### Technické prevedenie

