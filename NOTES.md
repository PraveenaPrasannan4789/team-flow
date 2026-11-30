# Angular Learning Notes – Team Flow

## 1. Angular CLI Commands

| Command | Purpose |
|---|---|
| `npm install -g @angular/cli` | Install Angular CLI globally |
| `ng version` | Check Angular version |
| `ng new team-flow` | Create a new Angular application |
| `cd team-flow` | Navigate into the project |
| `ng serve` | Start the development server |
| `ng serve --open` | Start the server and open the browser |
| `ng generate component employee` | Generate a component |
| `ng g c employee` | Short command to generate a component |
| `ng g s services/employee` | Generate a service |
| `ng g p pipes/employee` | Generate a custom pipe |
| `ng g d directives/highlight` | Generate a directive |
| `ng build` | Build the application |
| `ng test` | Run unit tests |
| `npm install` | Install project dependencies |

Default development URL: `http://localhost:4200`

## 2. Angular Project Structure

```text
team-flow/
├── src/
│   ├── app/
│   │   ├── employee/
│   │   │   ├── employee.ts
│   │   │   ├── employee.html
│   │   │   ├── employee.scss
│   │   │   └── employee.spec.ts
│   │   ├── app.ts
│   │   ├── app.html
│   │   ├── app.scss
│   │   ├── app.spec.ts
│   │   ├── app.config.ts
│   │   └── app.routes.ts
│   ├── main.ts
│   └── index.html
├── angular.json
├── package.json
└── tsconfig.json
```

- `.ts` – Component logic and properties.
- `.html` – User interface and template.
- `.scss` – Component styling.
- `.spec.ts` – Unit tests.
- `app.routes.ts` – Application routing.
- `app.config.ts` – Application configuration.
- `package.json` – Dependencies and scripts.
- `angular.json` – Angular workspace configuration.

## 3. Angular Components

A component is a reusable building block of an Angular application.

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-employee',
  imports: [],
  templateUrl: './employee.html',
  styleUrl: './employee.scss',
})
export class Employee {
  name = 'John';
}
```

### Important properties

- `selector`: HTML tag used to display the component.
- `imports`: Dependencies required by the standalone component.
- `templateUrl`: Location of the HTML template.
- `styleUrl`: Location of the stylesheet.
- `@Component`: Decorator that identifies the class as an Angular component.

### Using a child component

Import the component in the parent TypeScript file:

```typescript
import { Employee } from './employee/employee';
```

Add `Employee` to the parent's component `imports` array.

Use it in the parent HTML:

```html
<app-employee></app-employee>
```

## 4. Interpolation

Interpolation displays TypeScript values in HTML.

TypeScript:

```typescript
appName = 'TeamFlow';
```

HTML:

```html
<h1>{{ appName }}</h1>
```

Output: TeamFlow

Syntax:

```html
{{ expression }}
```

Data direction: TypeScript → HTML.

## 5. Property Binding

Property binding dynamically sets an HTML element or component property.

TypeScript:

```typescript
isButtonDisabled = true;
```

HTML:

```html
<button [disabled]="isButtonDisabled">
  Add Employee
</button>
```

- `true`: Button is disabled.
- `false`: Button is enabled.

Syntax:

```html
[property]="expression"
```

Data direction: TypeScript → HTML.

## 6. Event Binding

Event binding executes a TypeScript method when an event occurs.

HTML:

```html
<button (click)="showMessage()">
  Click Here
</button>
```

TypeScript:

```typescript
showMessage() {
  console.log('Welcome to TeamFlow');
}
```

Syntax:

```html
(event)="method()"
```

Data direction: HTML event → TypeScript.

Common events:

- `(click)`
- `(change)`
- `(input)`
- `(keydown)`
- `(keyup)`
- `(blur)`
- `(focus)`

## 7. Boolean Toggle

Used to switch between true and false.

```typescript
isButtonDisabled = true;

toggleButton() {
  this.isButtonDisabled = !this.isButtonDisabled;
}
```

The `!` operator reverses a Boolean value.

```typescript
!true  // false
!false // true
```

## 8. Conditional Rendering – @if

Displays HTML based on a condition.

TypeScript:

```typescript
isLoggedIn = true;
```

HTML:

```html
@if (isLoggedIn) {
  <p>Welcome to TeamFlow</p>
} @else {
  <p>Please log in</p>
}
```

Multiple conditions:

```html
@if (userRole === 'admin') {
  <p>Administrator</p>
} @else if (userRole === 'employee') {
  <p>Employee</p>
} @else {
  <p>Unknown user</p>
}
```

Legacy Angular syntax:

```html
<p *ngIf="isLoggedIn">Welcome</p>
```

`*ngIf` requires `NgIf` or `CommonModule` in standalone component imports.

Modern `@if` does not require an additional import.

## 9. Looping – @for

Used to display a collection of data.

TypeScript:

```typescript
employees = [
  { id: 1, name: 'John', role: 'Developer' },
  { id: 2, name: 'Sarah', role: 'Designer' },
  { id: 3, name: 'David', role: 'Manager' },
];
```

HTML:

```html
@for (employee of employees; track employee.id) {
  <p>{{ employee.name }} - {{ employee.role }}</p>
} @empty {
  <p>No employees found.</p>
}
```

Important:

- `employee`: Current item in the loop.
- `employees`: Array being iterated.
- `track employee.id`: Helps Angular identify each item efficiently.
- `@empty`: Displays content when the collection is empty.

Other available variables:

```html
@for (employee of employees; track employee.id) {
  <p>{{ $index + 1 }}. {{ employee.name }}</p>
}
```

- `$index`: Current item index.
- `$count`: Total number of items.
- `$first`: Whether the item is first.
- `$last`: Whether the item is last.
- `$even`: Whether the index is even.
- `$odd`: Whether the index is odd.

## 10. Switch Control Flow – @switch

Used when checking one value against multiple possible values.

```html
@switch (userRole) {
  @case ('admin') {
    <p>Administrator</p>
  }
  @case ('employee') {
    <p>Employee</p>
  }
  @default {
    <p>Unknown role</p>
  }
}
```

## 11. Two-Way Data Binding – ngModel

Synchronises the HTML input value with a TypeScript property.

Import:

```typescript
import { FormsModule } from '@angular/forms';
```

Add `FormsModule` to the component's imports array.

TypeScript:

```typescript
employeeName = '';
```

HTML:

```html
<input [(ngModel)]="employeeName" />

<p>Employee Name: {{ employeeName }}</p>
```

Syntax:

```html
[(ngModel)]="property"
```

Data direction: HTML ↔ TypeScript.

When the user changes the input, the property updates. When TypeScript changes the property, the input updates.

## 12. Parent-to-Child Communication – @Input

Used to pass data from a parent component to a child component.

Child – `employee.ts`:

```typescript
import { Input } from '@angular/core';

@Input() name = '';
```

Child – `employee.html`:

```html
<p>Employee Name: {{ name }}</p>
```

Parent – `app.ts`:

```typescript
employeeName = 'John';
```

Parent – `app.html`:

```html
<app-employee [name]="employeeName"></app-employee>
```

Process:

1. Parent has the employee name.
2. Property binding passes the name.
3. Child receives the name through `@Input()`.
4. Child displays the name.

Direction: Parent → Child.

## 13. Child-to-Parent Communication – @Output

Used to emit events from a child component to its parent.

Child – `employee.ts`:

```typescript
import { Output, EventEmitter } from '@angular/core';

@Output() employeeSelected = new EventEmitter<string>();

selectEmployee() {
  this.employeeSelected.emit(this.name);
}
```

Child – `employee.html`:

```html
<button (click)="selectEmployee()">
  Select Employee
</button>
```

Parent – `app.ts`:

```typescript
selectedEmployee = '';

onEmployeeSelected(name: string) {
  this.selectedEmployee = name;
}
```

Parent – `app.html`:

```html
<app-employee
  [name]="employeeName"
  (employeeSelected)="onEmployeeSelected($event)">
</app-employee>

<p>Selected Employee: {{ selectedEmployee }}</p>
```

Process:

1. User clicks the child component's button.
2. Child calls `selectEmployee()`.
3. `emit()` sends the employee name.
4. Parent listens to `employeeSelected`.
5. `$event` contains the emitted value.
6. Parent updates its property.

Direction: Child → Parent.

Remember:

- `@Input()` receives data.
- `@Output()` declares an event.
- `EventEmitter` emits the event.
- `$event` contains the emitted value.

## 14. Employee Search and Array Filtering

TypeScript:

```typescript
searchTerm = '';

get filteredEmployees() {
  return this.employees.filter((employee) =>
    employee.name
      .toLowerCase()
      .includes(this.searchTerm.trim().toLowerCase())
  );
}
```

HTML:

```html
<input
  type="text"
  [(ngModel)]="searchTerm"
  placeholder="Search employees"
/>

@for (employee of filteredEmployees; track employee.id) {
  <p>{{ employee.name }} - {{ employee.role }}</p>
} @empty {
  <p>No employees found.</p>
}
```

Important JavaScript methods:

| Method | Purpose |
|---|---|
| `filter()` | Returns matching items in a new array |
| `includes()` | Checks whether a value is present |
| `toLowerCase()` | Converts text to lowercase |
| `toUpperCase()` | Converts text to uppercase |
| `trim()` | Removes leading and trailing spaces |
| `length` | Returns the number of items or characters |

### Getter

```typescript
get filteredEmployees() {
  return this.employees.filter(/* condition */);
}
```

A getter is accessed like a property, without parentheses.

```html
{{ filteredEmployees.length }}
```

## 15. Angular Pipes

Pipes transform data for display in HTML.

Import:

```typescript
import { UpperCasePipe } from '@angular/common';
```

Add `UpperCasePipe` to the component imports array, or use `CommonModule`.

HTML:

```html
<p>{{ employee.name | uppercase }}</p>
```

Common built-in pipes:

| Pipe | Example output |
|---|---|
| `uppercase` | JOHN |
| `lowercase` | john |
| `titlecase` | John Smith |
| `date` | 30/11/2026 |
| `currency` | £100.00 |
| `percent` | 50% |
| `number` | 1,000 |
| `json` | JSON representation |

Examples:

```html
{{ employee.name | uppercase }}
{{ joiningDate | date:'dd/MM/yyyy' }}
{{ salary | currency:'GBP' }}
```

The required pipe must be available through the component's imports.

Pipes transform the displayed value without modifying the original property.

## 16. Conditional CSS Class Binding

Used to dynamically add or remove CSS classes.

HTML:

```html
<div [class.manager-highlight]="employee.role === 'Manager'">
  {{ employee.name }}
</div>
```

SCSS:

```scss
.manager-highlight {
  background-color: #e8f5e9;
  border-left: 4px solid green;
  padding: 10px;
}
```

Syntax:

```html
[class.className]="condition"
```

- Truthy condition: Class is applied.
- Falsy condition: Class is removed.

Multiple conditions:

```html
<div
  [class.manager-highlight]="
    employee.role === 'Manager' ||
    employee.role === 'Designer'
  ">
</div>
```

Alternative:

```html
<div
  [class.manager-highlight]="
    ['Manager', 'Designer'].includes(employee.role)
  ">
</div>
```

### Common mistake

Incorrect:

```typescript
employee.role === 'Manager' || 'Designer'
```

Correct:

```typescript
employee.role === 'Manager' ||
employee.role === 'Designer'
```

A non-empty string is truthy, so the incorrect condition always produces a truthy result.

## 17. Dynamic Style Binding

Used to dynamically change an element's CSS property.

TypeScript:

```typescript
getRoleColor(role: string): string {
  if (role === 'Manager') {
    return 'green';
  } else if (role === 'Designer') {
    return 'purple';
  } else {
    return 'blue';
  }
}
```

HTML:

```html
<p [style.color]="getRoleColor(employee.role)">
  {{ employee.role }}
</p>
```

Other examples:

```html
<div [style.backgroundColor]="'lightblue'"></div>

<p [style.fontSize.px]="20">Employee</p>
```

Difference:

- `[class.className]`: Adds or removes a CSS class.
- `[style.property]`: Sets an individual inline CSS property.

## 18. Ternary Operator

A shorter way to write simple if-else expressions.

Syntax:

```typescript
condition ? valueIfTrue : valueIfFalse
```

Example:

```typescript
const status = isLoggedIn ? 'Active' : 'Inactive';
```

Angular example:

```html
<p [style.color]="showRoleColours ? getRoleColor(employee.role) : 'black'">
  {{ employee.role }}
</p>
```

Toggle method:

```typescript
showRoleColours = true;

toggleRoleColours() {
  this.showRoleColours = !this.showRoleColours;
}
```

## 19. Template Reference Variables

Used to reference an element or component within a template.

```html
<input #searchInput type="text" />
```

`#searchInput` creates a reference to the input element.

It can also be used directly in the template:

```html
<input #searchInput type="text" />

<button (click)="searchInput.focus()">
  Focus Search
</button>
```

## 20. ViewChild and ElementRef

Used to access a template element or child component from TypeScript.

Import:

```typescript
import { ViewChild, ElementRef } from '@angular/core';
```

HTML:

```html
<input
  #searchInput
  type="text"
  [(ngModel)]="searchTerm"
  placeholder="Search employees"
/>

<button (click)="focusSearch()">
  Focus Search
</button>
```

TypeScript:

```typescript
@ViewChild('searchInput')
searchInput!: ElementRef<HTMLInputElement>;

focusSearch() {
  this.searchInput.nativeElement.focus();
}
```

Explanation:

- `@ViewChild`: Queries an element or component in the view.
- `'searchInput'`: Template reference variable name.
- `ElementRef`: Wrapper around the underlying element.
- `HTMLInputElement`: TypeScript type for an HTML input.
- `nativeElement`: Actual DOM element.
- `focus()`: Browser method that focuses the input.
- `!`: Definite assignment assertion.

Important:

- Declare `@ViewChild` inside the component class.
- A normal dynamic view query is available by `ngAfterViewInit`.
- The referenced element must exist before accessing it.
- `!` does not guarantee that the element exists at runtime.
- Prefer Angular data binding over directly modifying DOM values.

## 21. Keyboard Event Binding

Used to execute methods when specific keyboard keys are pressed.

HTML:

```html
<input
  #searchInput
  type="text"
  [(ngModel)]="searchTerm"
  (keydown.escape)="clearSearch()"
  placeholder="Search employees"
/>
```

TypeScript:

```typescript
clearSearch() {
  this.searchTerm = '';
  this.searchInput.nativeElement.focus();
}
```

Process:

1. User types into the search field.
2. `ngModel` updates `searchTerm`.
3. User presses Escape.
4. Angular executes `clearSearch()`.
5. `searchTerm` becomes empty.
6. Angular clears the input.
7. All employees are displayed again.

Other keyboard events:

```html
(keydown.enter)="submitForm()"

(keydown.escape)="clearSearch()"

(keydown.tab)="handleTab()"

(keydown.space)="handleSpace()"

(keyup)="handleKeyUp()"
```

The corresponding methods must exist in the component.

The same method can be reused with multiple events:

```html
<button (click)="clearSearch()">
  Clear Search
</button>
```

## 22. Important TypeScript and JavaScript Operators

| Operator | Meaning |
|---|---|
| `=` | Assignment |
| `===` | Strict equality |
| `!==` | Strict inequality |
| `&&` | Logical AND |
| `\|\|` | Logical OR |
| `!` | Logical NOT in expressions |
| `? :` | Ternary operator |
| `?.` | Optional chaining |
| `??` | Nullish coalescing |
| `++` | Increment |
| `--` | Decrement |

Examples:

```typescript
userRole === 'admin'

isLoggedIn && userRole === 'admin'

role === 'Manager' || role === 'Designer'

!isLoggedIn

employee?.name

employeeName ?? 'Unknown'
```

### Truthy and falsy values

Falsy values include:

```typescript
false
0
''
null
undefined
NaN
```

Truthy values include:

```typescript
true
1
'Designer'
'false'
[]
{}
```

A non-empty string is truthy even if its content is the word `false`.

## 23. Angular Unit Testing

Common Jasmine testing functions:

| Function | Purpose |
|---|---|
| `describe()` | Defines a test suite |
| `it()` | Defines an individual test |
| `beforeEach()` | Runs setup before each test |
| `afterEach()` | Runs cleanup after each test |
| `expect()` | Defines an assertion |
| `fdescribe()` | Focuses a test suite |
| `fit()` | Focuses an individual test |
| `xdescribe()` | Skips a test suite |
| `xit()` | Skips an individual test |

Example:

```typescript
describe('App', () => {
  it('should return green for a manager', () => {
    const app = new App();

    expect(app.getRoleColor('Manager')).toBe('green');
  });
});
```

Important:

- Use `fdescribe` and `fit` only temporarily while debugging.
- Revert them before committing or raising a PR.
- Run the relevant tests after making changes.

## 24. Common Angular Errors

### Component is not a known element

Cause: Child component is not imported correctly.

Solution: Import the child component and add it to the parent's component imports array.

### Can't bind to ngModel

Cause: `FormsModule` is missing.

Solution:

```typescript
import { FormsModule } from '@angular/forms';
```

Add it to component imports.

### Property or method does not exist on type App

Example:

```text
'clearSearch' does not exist on type 'App'.
```

Solution:

- Check whether the method exists in `app.ts`.
- Check spelling and capitalisation.
- Ensure the method is inside the component class.

### No pipe found with name uppercase

Solution: Import `UpperCasePipe` or `CommonModule`.

### Cannot read properties of undefined

Possible cause: Accessing a property or view reference before it is available.

Solution: Check initialization, lifecycle timing and whether the referenced element exists.

## 25. Git Commands

| Command | Purpose |
|---|---|
| `git status` | Check current changes |
| `git diff` | View unstaged changes |
| `git diff --staged` | View staged changes |
| `git add .` | Stage all changes in the current directory |
| `git add filename` | Stage a specific file |
| `git commit -m "message"` | Commit staged changes |
| `git push` | Push commits to remote |
| `git pull` | Fetch and integrate remote changes |
| `git fetch origin` | Fetch remote changes |
| `git branch` | List local branches |
| `git switch branch-name` | Switch branches |
| `git switch -c branch-name` | Create and switch to a branch |
| `git log --oneline` | View commit history |
| `git rebase origin/main` | Rebase onto remote main |
| `git rebase --continue` | Continue after resolving conflicts |
| `git rebase --abort` | Cancel an ongoing rebase |

### Standard development workflow

```bash
git switch main
git pull
git switch -c feat/employee-search
```

Implement the feature and test it.

```bash
git status
git diff
git add .
git diff --staged
git commit -m "feat: add employee search functionality"
git push -u origin feat/employee-search
```

Use the actual base branch required by the project.

## 26. Professional Commit Messages

Conventional commit prefixes:

| Prefix | Purpose |
|---|---|
| `feat:` | New functionality |
| `fix:` | Bug fix |
| `refactor:` | Code restructuring |
| `test:` | Test-related changes |
| `docs:` | Documentation |
| `style:` | Code formatting without behaviour changes |
| `chore:` | Maintenance tasks |
| `build:` | Build system or dependency changes |
| `ci:` | CI/CD configuration changes |

Examples from Team Flow:

```text
feat: add property binding for button state

feat: add role-based rendering using switch control flow

feat: add two-way binding for employee input

feat: add parent-to-child component communication

feat: add child-to-parent communication using @Output

feat: add employee search with dynamic filtering

feat: add employee name formatting using Angular pipes

feat: add conditional employee role highlighting

feat: implement dynamic role-based styling for employees

feat: implement search input focus using ViewChild

feat: add keyboard shortcut to clear employee search

test: remove focused test suite

docs: add Angular learning and revision notes
```

## 27. Angular Quick Reference

| Concept | Syntax | Purpose |
|---|---|---|
| Interpolation | `{{ value }}` | Display data |
| Property binding | `[property]="value"` | Set property |
| Event binding | `(click)="method()"` | Handle event |
| Two-way binding | `[(ngModel)]="value"` | Synchronise data |
| Conditional rendering | `@if` | Display conditionally |
| Looping | `@for` | Display collections |
| Switch | `@switch` | Match multiple cases |
| Input | `@Input()` | Receive parent data |
| Output | `@Output()` | Emit child events |
| Pipe | `value \| uppercase` | Transform display value |
| Class binding | `[class.active]` | Apply CSS class |
| Style binding | `[style.color]` | Apply inline style |
| Template reference | `#searchInput` | Reference template element |
| View query | `@ViewChild()` | Access view element |
| Keyboard event | `(keydown.escape)` | Handle Escape key |

## 28. Learning Progress and Next Topics

### Concepts practised

- [x] Angular project creation
- [x] Components
- [x] Interpolation
- [x] Property binding
- [x] Event binding
- [x] Boolean toggling
- [x] Conditional rendering
- [x] For loops
- [x] Switch control flow
- [x] Two-way data binding
- [x] Parent-to-child communication
- [x] Child-to-parent communication
- [x] Employee search and filtering
- [x] Angular pipes
- [x] Conditional class binding
- [x] Dynamic style binding
- [x] Ternary operators
- [x] Template reference variables
- [x] ViewChild and ElementRef
- [x] Keyboard event binding
