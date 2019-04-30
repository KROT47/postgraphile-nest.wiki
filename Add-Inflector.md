## What is it for?

If you're not happy with the default naming conventions in PostGraphile (or if you want to extend PostGraphile's functionality and use the inflection system to do so), you can use this decorator. A decorator for PostGraphile's [makeAddInflectorsPlugin](https://www.graphile.org/postgraphile/make-add-inflectors-plugin/).

## Decorator Parameters
Decorator takes a single parameter of type `AddInflectorOptions`

```typescript
interface AddInflectorOptions {
  inflector: string;
  overwriteExisting?: boolean;
}
```
## Method Parameters

Visit [PostGraphile's](https://www.graphile.org/postgraphile/make-add-inflectors-plugin/) docs, for more information about the parameters.
```typescript
@ProcessSchema({ inflector: '...' })
public inflector(typeName: string) {
...
}
```

## Example

If you want *Patch types to instead be called *ChangeSet, you could use the `ProcessSchema` to implement it.

**Note:** This example was taken from the [PostGraphile](https://www.graphile.org/postgraphile/make-add-inflectors-plugin/) docs, and updated to be used with the decorator.
```typescript
import { upperCamelCase } from 'graphile-build';

@Injectable()
export class CustomPostGraphileInflections {

  @ProcessSchema({ inflector: 'patchType', overwriteExisting: true })
  public inflector(typeName: string) {
    return upperCamelCase(`${typeName}-change-set`);
  }
}
```

**Be sure to add the class as a provider to your module**

```typescript
@Module({
  imports: [
    PostGraphileModule.forRoot({
      pgConfig: process.env.POSTGRAPHILE_URL,
    }),
  ],
  providers: [CustomPostGraphileInflections],
})
export class AppModule {}
```