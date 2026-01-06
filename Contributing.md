# Contributing to Proxmox4J

Thank you for your interest in contributing to Proxmox4J! This guide will help you get started.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Code Style](#code-style)
- [Testing](#testing)
- [Pull Request Process](#pull-request-process)
- [Areas for Contribution](#areas-for-contribution)

## Getting Started

### Prerequisites

- Java 21 is the default Java version of this project
- Gradle 7.x or higher
- Git
- A Proxmox VE test environment (recommended)

### Fork and Clone

1. Fork the repository on GitHub
2. Clone your fork:

```bash
git clone https://github.com/YOUR_USERNAME/Proxmox4J.git
cd Proxmox4J
```

3. Add upstream remote:

```bash
git remote add upstream https://github.com/FreshPerf/Proxmox4J.git
```

## Development Setup

### Build the Project

```bash
./gradlew build
```

### Run Tests

```bash
./gradlew test
```

### Generate JAR

```bash
./gradlew jar
```

The JAR will be located in `build/libs/`.

### IDE Setup

#### IntelliJ IDEA

1. Open IntelliJ IDEA
2. Select "Open" and choose the project directory
3. IntelliJ will automatically detect the Gradle project
4. Wait for dependency resolution to complete

#### Eclipse

1. Install the Buildship Gradle plugin
2. Import the project as a Gradle project
3. Wait for dependency resolution

#### VS Code

1. Install the Java Extension Pack
2. Install the Gradle for Java extension
3. Open the project folder

## Code Style

### Java Conventions

Follow standard Java naming conventions:

- **Classes**: PascalCase (e.g., `PveQemuVm`, `ProxmoxRequest`)
- **Methods**: camelCase (e.g., `getVersion()`, `startVm()`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `MAX_RETRIES`)
- **Variables**: camelCase (e.g., `vmid`, `nodeName`)

### Formatting

- Use 4 spaces for indentation (no tabs)
- Maximum line length: 120 characters
- Place opening braces on the same line
- Use meaningful variable names

### Example

```java
public class PveQemuVm {
    private final ProxmoxHttpClient client;
    private final String nodeName;
    private final int vmid;
    
    public ProxmoxRequest<PveTask> start() {
        return new ProxmoxRequest<>(() ->
            client.post("nodes/" + nodeName + "/qemu/" + vmid + "/status/start")
                .transformer(new TaskResponseTransformer())
                .execute(PveTask.class)
        );
    }
}
```

### JavaDoc

Add JavaDoc comments for all public APIs:

```java
/**
 * Starts the virtual machine.
 * 
 * @return ProxmoxRequest that executes the start operation and returns a PveTask
 */
public ProxmoxRequest<PveTask> start() {
    // implementation
}
```

## Testing

### Unit Tests

Write unit tests for all new functionality:

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class PveQemuVmTest {
    
    @Test
    void testVmCreation() {
        // Test implementation
        assertNotNull(vm);
        assertEquals(100, vm.vmid());
    }
}
```

### Integration Tests

For API operations, use integration tests with a test environment:

```java
@Test
void testStartVM() throws ProxmoxAPIError, InterruptedException {
    // Only runs if test.proxmox.host is set
    String host = System.getProperty("test.proxmox.host");
    if (host == null) {
        return;
    }
    
    Proxmox proxmox = createTestClient();
    PveTask task = proxmox.getNodes()
            .get("test-node")
            .getQemu()
            .get(100)
            .start()
            .execute();
    
    assertNotNull(task.getUpid());
}
```

### Running Specific Tests

```bash
# Run all tests
./gradlew test

# Run specific test class
./gradlew test --tests "PveQemuVmTest"

# Run tests matching pattern
./gradlew test --tests "*VM*"
```

## Pull Request Process

### 1. Create a Feature Branch

```bash
git checkout -b feature/my-new-feature
```

Use descriptive branch names:
- `feature/add-snapshot-support`
- `bugfix/fix-vm-cloning`
- `docs/improve-readme`

### 2. Make Your Changes

- Write clean, well-documented code
- Add tests for new functionality
- Update documentation if needed
- Follow the code style guidelines

### 3. Commit Your Changes

Write clear, descriptive commit messages:

```bash
git add .
git commit -m "Add snapshot support for QEMU VMs

- Implement snapshot creation
- Add snapshot deletion
- Add snapshot listing
- Include unit tests
- Update documentation"
```

Good commit message format:
```
Short summary (50 chars or less)

More detailed explanation if needed. Wrap at 72 characters.

- Bullet points for specific changes
- Reference issue numbers if applicable (#123)
```

### 4. Keep Your Branch Updated

```bash
git fetch upstream
git rebase upstream/main
```

### 5. Push to Your Fork

```bash
git push origin feature/my-new-feature
```

### 6. Create Pull Request

1. Go to your fork on GitHub
2. Click "New Pull Request"
3. Select your feature branch
4. Fill in the PR template:
   - **Title**: Clear, descriptive title
   - **Description**: What changes were made and why
   - **Testing**: How you tested the changes
   - **Related Issues**: Link to any related issues

### 7. Code Review

- Respond to review comments promptly
- Make requested changes in new commits
- Keep discussion professional and constructive
- Be open to feedback

### 8. Merge

Once approved, a maintainer will merge your PR.

## Areas for Contribution

We particularly welcome contributions in these areas:

### High Priority

1. **Missing API Endpoints**
   - Snapshot management (create, delete, rollback)
   - Backup operations
   - Pool management
   - Network configuration

2. **Documentation**
   - More code examples
   - Tutorial articles
   - API reference documentation
   - Troubleshooting guides

3. **Testing**
   - Increase test coverage
   - Integration test improvements
   - Mock server for unit tests

### Medium Priority

4. **Features**
   - Asynchronous API improvements
   - Reactive programming support
   - Connection pooling optimizations
   - Caching strategies

5. **Developer Experience**
   - Builder pattern improvements
   - Better error messages
   - Validation improvements

### Lower Priority (but still welcome!)

6. **Infrastructure**
   - CI/CD improvements
   - Performance benchmarks
   - Code quality tools
   - Release automation

7. **Examples**
   - Sample applications
   - Use case demonstrations
   - Best practice examples

## Specific Contribution Ideas

### Easy (Good First Issue)

- Add JavaDoc to undocumented methods
- Fix typos in documentation
- Add more unit tests
- Improve error messages

### Medium

- Implement missing API endpoints
- Add new builder options
- Improve existing tests
- Write tutorials

### Advanced

- Design new features
- Performance optimizations
- Architecture improvements
- Integration with other tools

## Code Review Guidelines

### For Contributors

- Ensure all tests pass
- Update documentation
- Keep PRs focused and small
- Respond to feedback constructively

### For Reviewers

- Be respectful and constructive
- Focus on the code, not the person
- Explain your suggestions
- Approve when ready

## Getting Help

- **Questions**: Open a [GitHub Discussion](https://github.com/FreshPerf/Proxmox4J/discussions)
- **Bugs**: Create an [Issue](https://github.com/FreshPerf/Proxmox4J/issues)
- **Chat**: Join our community on [Discord](http://discord.freshperf.fr/)

## License

By contributing, you agree that your contributions will be licensed under the GNU General Public License v3.0.

## Recognition

Contributors are recognized in:
- CONTRIBUTORS.md file
- Release notes
- Project README

Thank you for contributing to Proxmox4J!
