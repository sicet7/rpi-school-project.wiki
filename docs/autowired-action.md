# Autowired Actions

All Action in the `App\Actions` namespace will be autowired this means that
you can create constructors for your actions and depend on anything that is
defined in the container.

### Example:
```php
namespace App\Actions;

use App\Interfaces\ActionInterface;
use Nyholm\Psr7\Stream;
use Psr\Http\Message\RequestInterface;
use Psr\Http\Message\ResponseInterface;
use Slim\Interfaces\RouteCollectorInterface;
use Twig\Environment;

class Test implements ActionInterface
{

    /**
     * @var Environment
     */
    private Environment $twig;

    /**
     * Charts constructor.
     * @param Environment $twig
     */
    public function __construct(Environment $twig)
    {
        $this->twig = $twig;
    }

    /**
     * @inheritDoc
     */
    public static function register(RouteCollectorInterface $routeCollector): void
    {
        $routeCollector->map(['POST', 'PUT', 'PATCH', 'DELETE', 'HEAD', 'OPTIONS', 'GET'], '/test', static::class);
    }

    /**
     * @inheritDoc
     */
    public function __invoke(RequestInterface $request, ResponseInterface $response, array $args): ResponseInterface
    {
        return $response->withStatus(204)->withBody(Stream::create($this->twig->render('index.twig', [
            'title' => 'My Page Title', 
        ])));
    }
}
```