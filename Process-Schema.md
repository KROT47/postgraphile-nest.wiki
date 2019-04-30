## What is it for?

This decorator allows you to modify a field for a Graphql type and apply specific logic around it.
A decorator for PostGraphile's [makeProcessSchemaPlugin](https://www.graphile.org/postgraphile/make-process-schema-plugin/).

## Decorator Parameters
none

## Method Parameters

Visit [PostGraphile's](https://www.graphile.org/postgraphile/make-process-schema-plugin/) docs, for more information about the parameters.
```typescript
@ProcessSchema()
public addSchemaEnhancement(schema: GraphQLSchema) {
...
}
```

`GraphQLSchema` is part of the **graphql** npm package.
## Example

Function must either return the same schema (e.g. if you're doing a read-only operation, or mutating the schema directly) or return an alternative schema (e.g. a derivative).

`ProcessSchema` decorator requires a provider class so it can be passed to the nestjs application.

```typescript
@Injectable()
export class PostGraphileEnhancements {

  constructor(private thirdPartyEnhancementService: ThirdPartyEnhancementService) {}

  @ProcessSchema()
  public addSchemaEnhancement(schema: GraphQLSchema) {
    return this.thirdPartyEnhancementService.alterSchema(schema);
  }
}
```

```typescript
@Module({
  imports: [
    PostGraphileModule.forRoot({
      pgConfig: process.env.POSTGRAPHILE_URL,
    }),
  ],
  providers: [PostGraphileEnhancements],
})
export class AppModule {}
```