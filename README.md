import pygame
import random
import sys

# Initialize pygame
pygame.init()

# Screen setup
WIDTH, HEIGHT = 800, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Ball Catcher Game")

# Colors
WHITE = (255, 255, 255)
BLUE = (0, 100, 255)
RED = (255, 50, 50)
BLACK = (0, 0, 0)

# Player (basket)
basket_width, basket_height = 100, 20
basket_x = WIDTH // 2 - basket_width // 2
basket_y = HEIGHT - 50
basket_speed = 10

# Ball
ball_radius = 15
ball_x = random.randint(ball_radius, WIDTH - ball_radius)
ball_y = 0
ball_speed = 5

# Score
score = 0
font = pygame.font.SysFont(None, 40)

# Game loop
clock = pygame.time.Clock()

running = True
while running:
    screen.fill(WHITE)
    
    # Event handling
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()

    # Key press handling
    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT] and basket_x > 0:
        basket_x -= basket_speed
    if keys[pygame.K_RIGHT] and basket_x < WIDTH - basket_width:
        basket_x += basket_speed

    # Move the ball
    ball_y += ball_speed

    # Check if ball caught
    if (basket_y < ball_y + ball_radius < basket_y + basket_height and
        basket_x < ball_x < basket_x + basket_width):
        score += 1
        ball_y = 0
        ball_x = random.randint(ball_radius, WIDTH - ball_radius)

    # Missed the ball
    if ball_y > HEIGHT:
        score = 0
        ball_y = 0
        ball_x = random.randint(ball_radius, WIDTH - ball_radius)

    # Draw everything
    pygame.draw.rect(screen, BLUE, (basket_x, basket_y, basket_width, basket_height))
    pygame.draw.circle(screen, RED, (ball_x, ball_y), ball_radius)

    # Display score
    text = font.render(f"Score: {score}", True, BLACK)
    screen.blit(text, (10, 10))

    # Update display
    pygame.display.flip()
    clock.tick(60)

