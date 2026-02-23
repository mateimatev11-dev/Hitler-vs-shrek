import pygame

pygame.init()
screen = pygame.display.set_mode((800, 400))
clock = pygame.time.Clock()
p1_pos = [100, 300]
p2_pos = [600, 300]

running = True
while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    keys = pygame.key.get_pressed()
   (A/D)
    if keys[pygame.K_a]: p1_pos[0] -= 5
    if keys[pygame.K_d]: p1_pos[0] +=

    if keys[pygame.K_LEFT]: p2_pos[0] -= 5
    if keys[pygame.K_RIGHT]: p2_pos[0] += 5

    screen.fill((255, 255, 255)) 
      me.draw.rect(screen, (0, 255, 0), (*p1_pos, 50, 80)) # Шрек (Зелен)
    pygame.draw.rect(screen, (255, 0, 0), (*p2_pos, 50, 80)) # Опонент (Червен)

    pygame.display.flip()
    clock.tick(60)

pygame.quit()
