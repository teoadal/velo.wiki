## Query

### Add query pipeline

```cs
var dependencyProvider = new DependencyCollection()
      .AddEmitter()
      .AddQueryPreProcessor<PreProcessor>()
      .AddQueryProcessor<Processor>()
      .AddQueryPostProcessor<PostProcessor>(DependencyLifetime.Scoped)
      .AddScoped(typeof(IQueryBehaviour<>), typeof(MeasureBehaviour<>))
```

### Add action query processor with context

```cs
var dependencyProvider = new DependencyCollection()
      .AddEmitter()
      .AddQueryProcessor<Query, IBooRepository, Boo>((query, repository) => repository.Get(query.Payload))
      .AddQueryProcessor<Query, Boo>(query => closure.Get(query.Payload))
```