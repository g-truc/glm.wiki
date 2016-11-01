```cpp
#include <glm/vec3.hpp>// glm::vec3
#include <glm/geometric.hpp>// glm::cross, glm::normalize

void computeNormal(triangle & Triangle)
{
    glm::vec3 const & a = Triangle.Position[0];
    glm::vec3 const & b = Triangle.Position[1];
    glm::vec3 const & c = Triangle.Position[2];
    Triangle.Normal = glm::normalize(glm::cross(c - a, b - a));
}
```