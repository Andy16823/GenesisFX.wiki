`
package application;
	

import java.util.Random;
import java.util.Vector;

import gfx.Game;
import gfx.GameCallbacks;
import gfx.GameElement;
import gfx.Layer;
import gfx.gfxScene;
import gfx.behaviors.AnimationBehavior;
import gfx.behaviors.BoxCollider;
import gfx.behaviors.Collider;
import gfx.elements.Sprite;
import gfx.graphics.Animation;
import gfx.graphics.Animator;
import gfx.graphics.Camera;
import gfx.graphics.GraphicsContext2D;
import gfx.graphics.TextureAtlas;
import gfx.graphics.gfxImage;
import gfx.math.Vector2;
import javafx.application.Application;
import javafx.stage.Stage;
import javafx.scene.Scene;
import javafx.scene.canvas.Canvas;
import javafx.scene.canvas.GraphicsContext;
import javafx.scene.image.Image;
import javafx.scene.image.WritableImage;
import javafx.scene.input.KeyCode;
import javafx.scene.layout.BorderPane;


public class Main extends Application implements GameCallbacks {
	Sprite player;
	Game game;
	gfxScene mainScene;
	Camera camera;
	AnimationBehavior animationBehavior;
	BoxCollider playerCollider;
	
	@Override
	public void start(Stage primaryStage) {
		try {
			game = new Game(800, 600, 100, this);
			game.getAssets().addRessource(new gfx.ImageRessource("tree_1.png"));
			game.getAssets().addRessource(new gfx.ImageRessource("tree_2.png"));
			game.getAssets().addRessource(new gfx.ImageRessource("tree_3.png"));
			game.getAssets().addRessource(new gfx.ImageRessource("tree_4.png"));
			game.getAssets().addRessource(new gfx.ImageRessource("stone_1.png"));
			game.getAssets().addRessource(new gfx.ImageRessource("grass.png"));
			game.getAssets().addRessource(new gfx.ImageRessource("chara6.png"));		
			
			TextureAtlas characterTiles = new TextureAtlas("chars", 52, 72, (Image) game.getAssets().getRessource("chara6.png").getValue());
			Animation moveUpAnimation = new Animation("PlayerMoveUp", 0, 3, 2, characterTiles);
			Animation moveDownAnimation = new Animation("PlayerMoveDown", 0, 0, 2, characterTiles);
			Animation moveLeftAnimation = new Animation("PlayerMoveLeft", 0, 1, 2, characterTiles);
			Animation moveRightAnimation = new Animation("PlayerMoveRight", 0, 2, 2, characterTiles);		
			
			
			mainScene = new gfxScene("mainScene", game.getRoot());
			mainScene.addLayer(new Layer("backgroundLayer"));
			mainScene.addLayer(new Layer("playerLayer"));
			mainScene.addLayer(new Layer("terrainLayer"));
			mainScene.addLayer(new Layer("aiLayer"));
			
			player = new Sprite("Player", new Vector2(2000, 2000), new Vector2(52, 72), characterTiles.getTile(1, 0));
			animationBehavior = new AnimationBehavior(100);
			animationBehavior.addAnimation(moveLeftAnimation);
			animationBehavior.addAnimation(moveRightAnimation);
			animationBehavior.addAnimation(moveDownAnimation);
			animationBehavior.addAnimation(moveUpAnimation);		
			player.addBehavior(animationBehavior);
			playerCollider = new BoxCollider();
			player.addBehavior(playerCollider);
			mainScene.addGameElment("playerLayer", player);
			
			generateWorld(22222, 8000, 8000);
			
			BorderPane root = new BorderPane();
			Scene scene = new Scene(root,400,400);
			
			camera = new gfx.graphics.Camera(0, 0, 800, 600);
			camera.setScene(mainScene);
		
			scene.getStylesheets().add(getClass().getResource("application.css").toExternalForm());
			primaryStage.setScene(mainScene);
			primaryStage.show();
			game.addScene(mainScene);
			game.loadScene("mainScene");
			game.start();
		} catch(Exception e) {
			e.printStackTrace();
		}
	}
	
	
	public void generateWorld(int seed, int width, int height) {
		Random rnd = new Random(seed);
		gfxImage image = new gfxImage(width, height);
		GraphicsContext g2d = image.getGraphicsContex();
		for(int y = 0; y < 250; y++) {
			for(int x = 0; x < 250; x++) {
				g2d.drawImage((Image) game.getAssets().getRessource("grass.png").getValue(), x * 16, y * 16);
			}
		}		
		image.flush();
		mainScene.addGameElment("backgroundLayer", new gfx.elements.Sprite("", new Vector2(0,0), new Vector2(width,height), image));
		
		int maxTrees = 750;
		int minTrees = 450;
		int trees = rnd.nextInt(maxTrees) + minTrees;
		Vector<Sprite> treeVect = new Vector<>();
		for(int i = 0; i < trees; i++) {
			int x = rnd.nextInt(width);
			int y = rnd.nextInt(height);
			for(Sprite sprite : treeVect) {
				if(!sprite.containsPoint(x, y)) {
					continue;
				}
			}
			int tVar = rnd.nextInt(3);
			Sprite treeSprite = new Sprite("tree_" + i, new Vector2(x, y), new Vector2(96,96), (Image) game.getAssets().getRessource("tree_1.png").getValue());
			treeSprite.addBehavior(new BoxCollider());
			mainScene.addGameElment("terrainLayer", treeSprite);
			playerCollider.addElement(treeSprite);
			System.out.println("Tree generated at " + x + " " + y);
			treeVect.add(treeSprite);
		}
		System.out.println("Total amount of trees " + treeVect.size() + " / " + trees ); 
	}
	public static void main(String[] args) {
		launch(args);
	}

	@Override
	public void afterRender(Game arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void beforeRender(Game arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void beforeStart(Game arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onEnd(Game arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onUpdate(Game arg0) {
		// TODO Auto-generated method stub
		if(game.getSelectedScene().getInput().isIsInput()) {
			
			double movementSpeed = 1.5;
			
			if(game.getSelectedScene().getInput().isKeyDown(KeyCode.S.getCode())) {
				player.getLocation().addY(movementSpeed);
				animationBehavior.playAnimation("PlayerMoveDown");
				animationBehavior.setFrame();
				if(playerCollider.isCollision()) {
					player.getLocation().addY(-movementSpeed);
				}
			}
			else if(game.getSelectedScene().getInput().isKeyDown(KeyCode.W.getCode())) {
				player.getLocation().addY(-movementSpeed);
				animationBehavior.playAnimation("PlayerMoveUp");
				animationBehavior.setFrame();
				if(playerCollider.isCollision()) {
					player.getLocation().addY(movementSpeed);
				}
			}
			else if(game.getSelectedScene().getInput().isKeyDown(KeyCode.D.getCode())) {
				player.getLocation().addX(movementSpeed);
				animationBehavior.playAnimation("PlayerMoveRight");
				animationBehavior.setFrame();
				if(playerCollider.isCollision()) {
					player.getLocation().addX(-movementSpeed);
				}
			}
			else if(game.getSelectedScene().getInput().isKeyDown(KeyCode.A.getCode())) {
				animationBehavior.playAnimation("PlayerMoveLeft");
				player.getLocation().addX(-movementSpeed);
				animationBehavior.setFrame();
				if(playerCollider.isCollision()) {
					player.getLocation().addX(movementSpeed);
				}
			}
		}
		
		GameElement e = playerCollider.getCollision();
		if(e != null) {
			System.out.println("Collision with " + e.getName());
		}
		
		camera.snapToGameElement(player);
	}
}

`