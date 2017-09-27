```bash
npm install -g @angular/cli
ng new ng2-cookies-test
cd ng2-cookies-test
npm install --save ng2-cookies
code .
ng serve
```
Edit the `app.component.html` to be like this:
```html
<h1>
  {{title}}
</h1>

<table>
  <thead>
    <tr>
      <td colspan="2">Cookies:</td>
    </tr>
    <tr>
      <th>Name</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr *ngFor="let cookie of keys">
      <td>{{cookie}}</td>
      <td>{{cookies[cookie]}}</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td>
        <label for="iName">Name:</label>
        <span><input type="text" id="iName" [(ngModel)]="cName"></span>
      </td>
      <td>
        Value:
        <span><input type="text" [(ngModel)]="cValue"></span>
        <input type="button" value="Add" (click)="addCookie(cName, cValue)">
      </td>
    </tr>
    <tr>
      <td colspan="2">
        Name:
        <span><input type="text" [(ngModel)]="rName"></span>
        <input type="button" value="Remove" (click)="removeCookie(rName)">
        <input type="button" value="Remove All" (click)="removeAll()">
      </td>
    </tr>
    <tr>
      <td colspan="2">
        Name:
        <span><input type="text" [(ngModel)]="checkName"></span>
        <input type="button" value="Check" (click)="checkCookie(checkName)">
      </td>
    </tr>
  </tfoot>
</table>
```
Edit the `app.component.ts` to be like that:
```typescript
import { Component } from '@angular/core';
import { CookieService } from 'ng2-cookies';

@Component({
  selector: 'app-root',
  providers: [ CookieService ],
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'app works!';
  cookies: Object;
  keys: Array<string>;
  cName: string;
  cValue: string;
  rName: string;
  checkName: string;

  constructor( public cookieService: CookieService ) {
    this.update();
    console.log(this.cookies);
  }
  update() {
    this.cookies = this.cookieService.getAll();
    this.keys = Object.keys(this.cookies);
  }
  addCookie(cName: string, cValue: string) {
    console.log('Adding: ', cName, cValue);
    this.cookieService.set(cName, cValue);
    this.update();
  }
  removeCookie(rName: string) {
    console.log('Removing: ', rName);
    this.cookieService.delete(rName);
    this.update();
  }
  removeAll() {
    console.log('Removing all cookies');
    this.cookieService.deleteAll();
    this.update();
  }
  checkCookie() {
    console.log('Checking: ', this.checkName);
    console.log(this.cookieService.check(this.checkName));
    window.alert('Check cookie ' + this.checkName + ' returned ' + this.cookieService.check(this.checkName));
  }
}
```
Open your browser and navigate to http://localhost:4200/