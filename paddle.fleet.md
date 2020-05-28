## paddle.fleet API Spec

### About RoleMaker

- [] MPISymetricRoleMaker
- [x] UserDefinedRoleMaker
- [] UserDefinedCollectiveRoleMaker
- [x] PaddleCloudRoleMaker
- [] GeneralRoleMaker

``` python
import paddle.fleet as fleet
role_maker = PaddleCloudRoleMaker()
fleet.init(role_maker)
```

collective training
``` python
import paddle.fleet as fleet
role_maker = PaddleCloudRoleMaker(collective=True)
fleet.init(role_maker)
```

### About Fleet

``` python

```

