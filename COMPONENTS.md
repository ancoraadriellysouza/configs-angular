# 📘 Documentação – Estrutura Angular com Git

## 🛠️ Criação de Estrutura Angular

### 1. Criar um **Módulo** com Roteamento

```bash
ng g module file-system --routing
```

👉 Gera:

```
file-system/
 ├── file-system.module.ts
 └── file-system-routing.module.ts
```

* **`file-system.module.ts`** → centraliza declarações de componentes, diretivas e serviços.
* **`file-system-routing.module.ts`** → define rotas específicas do módulo.

---

### 2. Criar o **Componente Principal**

```bash
ng g component file-system --module file-system
```

👉 Além dos arquivos abaixo, o Angular CLI já adiciona automaticamente o componente nas `declarations` do `FileSystemModule` indicado pela flag `--module`.

```
file-system/
 ├── file-system.component.ts
 ├── file-system.component.html
 ├── file-system.component.scss
 └── file-system.component.spec.ts
```

Caso o módulo tenha sido criado sem roteamento, lembre-se de importar manualmente o `CommonModule` e, quando necessário, o `RouterModule`.

---

### 3. Criar **Subpastas de Organização**

```bash
mkdir file-system/components
mkdir file-system/directives
mkdir file-system/models
mkdir file-system/services
```

---

### 4. Criar **Componentes Filhos** dentro de `components/`

```bash
ng g component file-system/components/nome-do-componente --module file-system
```

👉 Com a flag `--module file-system` o Angular CLI já adiciona automaticamente o componente às `declarations` do `FileSystemModule`.

---

### 5. Criar **Directives** dentro de `directives/`

```bash
ng g directive file-system/directives/nome-da-directive --module file-system
```

👉 O CLI já realiza o registro nas `declarations` do `FileSystemModule`.

---

### 6. Criar **Services** dentro de `services/`

```bash
ng g service file-system/services/nome-do-service
```

👉 São registrados no `providers` do `file-system.module.ts`:

```ts
import { NomeDoService } from './services/nome-do-service.service';

@NgModule({
  providers: [NomeDoService]
})
export class FileSystemModule {}
```

⚡ Observação: caso o service tenha `providedIn: 'root'`, não precisa registrar manualmente no módulo.

---

### 7. Criar **Models/Interfaces** dentro de `models/`

```bash
ng g interface file-system/models/nome-do-model
# ou
ng g class file-system/models/nome-do-model
```

Exemplo:

```ts
// models/supervisor-order.ts
export interface ISupervisorOrder {
  value: number;
  customers: string;
  orders: number;
}
```

E importar no componente ou serviço que usar:

```ts
import { ISupervisorOrder } from '../models/supervisor-order';
```

---

## ⚙️ Estrutura Final

```
file-system/
 ├── components/
 │    └── nome-do-componente/
 ├── directives/
 │    └── nome-da-directive.directive.ts
 ├── models/
 │    └── nome-do-model.ts
 ├── services/
 │    └── nome-do-service.service.ts
 ├── file-system-routing.module.ts
 ├── file-system.module.ts
 ├── file-system.component.ts
 ├── file-system.component.html
 ├── file-system.component.scss
 └── file-system.component.spec.ts
```

